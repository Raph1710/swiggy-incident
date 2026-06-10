# Architecture — SwiftEats: Before and After

---

## Section 1 — Current Architecture (The Monolith)

```
                        180M Push Notifications
                                │
                                ▼
                    ┌─────────────────────┐
                    │   14M Users (60s)   │
                    └─────────────────────┘
                                │
                                │  Up to 1,920,000 RPS theoretical
                                │
                                ▼
                 ┌──────────────────────────────┐
                 │        Single Public IP       │  ← ⚠️ No load balancer.
                 │    (No DNS failover, no ALB)  │     Single point of failure.
                 └──────────────────────────────┘
                                │
                                ▼
          ┌─────────────────────────────────────────────────┐
          │           Node.js Express Process               │
          │           1 CPU / 4 GB RAM / t3.medium          │
          │                                                  │
          │  Handles ALL of:                                 │
          │  • REST API requests           ← ⚠️ Failure 2:  │
          │  • Static image serving          Event loop      │
          │  • Payment processing            saturates at    │
          │  • Promo validation              12–15k RPS      │
          │  • Session management                            │
          │                                                  │
          │  Serves images directly from disk ← ⚠️ Failure 5│
          │  fs.createReadStream() on event     NIC saturates│
          │  loop — blocks API processing       at ~10k users│
          └─────────────────────────────────────────────────┘
                    │                      │
                    │ pg-pool              │ Synchronous
                    │ max: 100 conns       │ Razorpay API call
                    ▼                      ▼
     ┌──────────────────────┐    ┌──────────────────────┐
     │   PostgreSQL (single)│    │   Razorpay External  │
     │   max_connections=100│    │   API (200–2000ms)   │
     │                      │    │                      │
     │ ← ⚠️ Failure 1:      │    │ ← ⚠️ Failure 3:      │
     │   Pool exhausts at   │    │   Each call holds 1  │
     │   ~394 RPS. All new  │    │   DB connection for  │
     │   queries queue then │    │   up to 2s, starving │
     │   OOM Node.js.       │    │   all other queries. │
     │                      │    │                      │
     │ ← ⚠️ Failure 4:      │    └──────────────────────┘
     │   Promo code table   │
     │   has no row-level   │
     │   locking. Race      │
     │   condition grants   │
     │   promo to millions. │
     └──────────────────────┘
```

**Summary of Weaknesses:**

| # | Component | Failure |
|---|---|---|
| 1 | PostgreSQL (max_connections=100) | Pool exhausts at ~394 RPS |
| 2 | Single Node.js process | Event loop saturates at 12–15k RPS |
| 3 | Synchronous Razorpay calls holding DB connections | Pool depleted faster by payment traffic |
| 4 | Promo validation without row locking | Race condition grants unlimited discounts |
| 5 | Node.js serving static assets | NIC saturation, event loop blocked |

---

## Section 2 — New Architecture (Handles 10M Concurrent Users)

```
                         180M Push Notifications
                                  │
                                  ▼
                     ┌────────────────────────┐
                     │     14M Users (60s)     │
                     └────────────────────────┘
                                  │
                                  ▼
          ┌───────────────────────────────────────────┐
          │          AWS CloudFront CDN               │
          │  Edge Locations: 400+ globally            │
          │                                           │
          │  Caches:                                  │
          │  • Static assets (images, JS, CSS) TTL=1y │
          │  • Home feed restaurant list     TTL=60s  │
          │  • Menu pages                    TTL=120s │
          │  • Promo banner images           TTL=300s │
          │                                           │
          │  Cache hit rate target: ~92%              │
          │  Only ~8% of requests reach origin        │
          └───────────────────────────────────────────┘
                    │                    │
           Cache HIT│                   │Cache MISS (~8%)
           (served  │                   │(forwarded to ALB)
           from edge│                   │
           no origin│                   ▼
           load)    │   ┌──────────────────────────────┐
                    │   │  Application Load Balancer   │
                    │   │                              │
                    │   │  • SSL/TLS termination       │
                    │   │  • Health checks every 10s  │
                    │   │  • Rate limiting:            │
                    │   │    100 req/s per IP (burst)  │
                    │   │  • Sticky sessions disabled  │
                    │   │  • Routes /api/* to Node.js  │
                    │   │  • Routes /static/* to CF    │
                    │   └──────────────────────────────┘
                    │                    │
                    │                    │
                    │        ┌───────────┴───────────┐
                    │        ▼                       ▼
                    │  ┌──────────┐           ┌──────────┐
                    │  │ Node.js  │    ...     │ Node.js  │
                    │  │Instance 1│           │Instance N│
                    │  │t3.medium │           │t3.medium │
                    │  └──────────┘           └──────────┘
                    │        │                       │
                    │        └───────────┬───────────┘
                    │                    │
                    │   Auto Scaling Group:
                    │   • Baseline: 4 instances
                    │   • Scale-out trigger: CPU > 60% for 1 min
                    │     OR ALB request queue > 100
                    │   • Max: 20 instances
                    │   • Scale-in: CPU < 30% for 5 min
                    │
                    │                    │
                    │                    ▼
                    │   ┌──────────────────────────────┐
                    │   │     Redis (ElastiCache)       │
                    │   │     cache.r6g.large           │
                    │   │                               │
                    │   │  Caches:                      │
                    │   │  • Session tokens    TTL=24h  │
                    │   │  • Restaurant list   TTL=60s  │
                    │   │  • Menu data         TTL=120s │
                    │   │  • Promo remaining count      │
                    │   │                               │
                    │   │  Promo race condition fix:    │
                    │   │  WATCH + MULTI/EXEC atomic    │
                    │   │  decrement on promo counter.  │
                    │   │  If counter = 0, reject.      │
                    │   │  DB write is async / eventual.│
                    │   └──────────────────────────────┘
                    │                    │
                    │                    ▼
                    │   ┌──────────────────────────────┐
                    │   │          PgBouncer            │
                    │   │  (Connection Pooler)          │
                    │   │                               │
                    │   │  Mode: transaction pooling    │
                    │   │  max client connections: 5000 │
                    │   │  server pool size: 90         │
                    │   │                               │
                    │   │  Multiplexes thousands of     │
                    │   │  Node.js connections onto     │
                    │   │  90 real PG connections.      │
                    │   │  Node.js never holds a PG     │
                    │   │  connection between queries.  │
                    │   └──────────────────────────────┘
                    │                    │
                    │         ┌──────────┴──────────┐
                    │         ▼                     ▼
                    │  ┌─────────────┐    ┌──────────────────┐
                    │  │ PostgreSQL  │    │  Read Replicas   │
                    │  │  Primary    │    │  (2x r6g.large)  │
                    │  │ r6g.xlarge  │    │                  │
                    │  │             │    │  Handle:         │
                    │  │ Writes only:│    │  • Menu reads    │
                    │  │  • Orders   │    │  • Restaurant    │
                    │  │  • Payments │    │    searches      │
                    │  │  • Promo    │    │  • Order history │
                    │  │    redempt. │    │  • User profiles │
                    │  └─────────────┘    └──────────────────┘
                    │
                    │   ┌──────────────────────────────┐
                    │   │          AWS SQS              │
                    │   │  (Payment Queue)              │
                    │   │                               │
                    │   │  Node.js writes payment job   │
                    │   │  to SQS and immediately       │
                    │   │  returns HTTP 202 Accepted    │
                    │   │  to user (order confirmed,    │
                    │   │  payment processing).         │
                    │   │                               │
                    │   │  Visibility timeout: 30s      │
                    │   │  DLQ after 3 retries          │
                    │   └──────────────────────────────┘
                    │                    │
                    │                    ▼
                    │   ┌──────────────────────────────┐
                    │   │     Payment Worker Service   │
                    │   │  (separate Node.js process)  │
                    │   │  2x t3.small instances       │
                    │   │                               │
                    │   │  Polls SQS, calls Razorpay,  │
                    │   │  writes result to DB.         │
                    │   │  Isolated from API servers — │
                    │   │  Razorpay latency never        │
                    │   │  affects DB connection pool   │
                    │   │  on the API tier.             │
                    │   └──────────────────────────────┘
```

---

## Section 3 — Component Justification Table

| Component | Failure It Prevents | How It Prevents It |
|---|---|---|
| **CloudFront CDN** | Failure 5: NIC saturation | Serves all static assets (images, JS, CSS) from 400+ edge locations. Node.js never receives image requests. Reduces origin load by ~92% on image-heavy home feeds. |
| **Application Load Balancer** | Failure 2: Single process SPOF | Distributes traffic across multiple Node.js instances. Health checks remove crashed nodes in <30s. Rate limiting blocks abusive IPs before they reach app servers. |
| **Auto Scaling Group (Node.js)** | Failure 2: Event loop saturation | Adds new Node.js instances when CPU > 60%. Scales from 4 to 20 instances, raising the effective RPS ceiling from ~15k to ~300k. |
| **Redis (ElastiCache)** | Failure 4: Promo race condition; Failure 1: DB overload | Atomic INCR/DECR operations on promo counters eliminate the read-modify-write race. Caching restaurant lists and menus removes ~80% of read queries from PostgreSQL. |
| **PgBouncer** | Failure 1: PostgreSQL connection pool exhaustion | Transaction-mode pooling multiplexes 5,000 client connections onto 90 server connections. Node.js never holds an idle PG connection. Eliminates pool exhaustion at the DB layer. |
| **PostgreSQL Primary (r6g.xlarge)** | Failure 1: Undersized DB | Larger instance handles more concurrent transactions. Accepts only writes — not burdened by read traffic. |
| **PostgreSQL Read Replicas (×2)** | Failure 1: DB read overload | All SELECT queries (menus, restaurant lists, order history) routed to replicas. Primary handles writes only, reducing contention. |
| **AWS SQS Payment Queue** | Failure 3: Synchronous payment amplification | Payment requests are queued asynchronously. Node.js returns 202 immediately, releasing the HTTP connection and DB connection. Razorpay latency is fully isolated from the API tier. |
| **Payment Worker Service** | Failure 3: Synchronous payment amplification | Dedicated process calls Razorpay and writes results to DB. Has its own DB connection budget. Razorpay slowness causes worker backlog — never API server backlog. |
