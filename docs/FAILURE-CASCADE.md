# Failure Cascade Analysis — SwiftEats World Cup Incident

## System Baseline (Before the Event)

Single Node.js Express process, 1 CPU, 4 GB RAM.  
Single PostgreSQL instance, `max_connections = 100`.  
No cache, no CDN, no load balancer, no auto-scaling.  
Synchronous Razorpay payment calls hold a DB connection for 200–2000 ms each.  
Static assets served by the same Node.js process.

**Weakest component:** PostgreSQL connection pool (hard limit: 100).  
**Hard limit:** 100 simultaneous DB connections — exhausted long before compute saturates.  
**What fails first:** The DB pool. At ~394 RPS (see math below), every connection slot is occupied and all new requests begin queuing, stalling the event loop and triggering a cascade.

---

## Section 1 — Traffic Simulation Math

### Inputs

| Variable | Value |
|---|---|
| Push notification recipients | 180,000,000 |
| Click-through rate | 8% |
| Users who open the app | 14,400,000 |
| Spike concentration window | 60 seconds |

### API Calls Per User in the First 60 Seconds

A user who taps a food-delivery notification makes roughly these calls in the first minute:

| Call | Count |
|---|---|
| Auth / session refresh | 1 |
| Home feed (restaurant list) | 1 |
| Promo code validation | 1 |
| Restaurant menu load | 2 |
| Add-to-cart / cart update | 2 |
| Place order + payment initiation | 1 |
| **Total** | **~8 calls** |

### Peak RPS Calculation

```
Peak RPS = (active_users × calls_per_user) / window_seconds
         = (14,400,000 × 8) / 60
         = 115,200,000 / 60
         = 1,920,000 RPS   ← theoretical maximum from the user side
```

Even if only **1 in 100 users** completes the full funnel before the system collapses:

```
Effective peak RPS = 1,920,000 / 100 ≈ 19,200 RPS
```

The Node.js event loop on a t3.medium saturates at ~12,000–15,000 RPS.  
The DB pool exhausts far earlier — at ~394 RPS (see Section 2).  
**The system never sees 19,200 RPS. It is already dead at 394 RPS.**

---

## Section 2 — Component Capacity Numbers

### Hard Limits

| Component | Hard Limit | Notes |
|---|---|---|
| PostgreSQL `max_connections` | 100 | Configured limit — not theoretical |
| Node.js event loop (t3.medium) | ~12,000–15,000 RPS | Before callback queue backs up |
| Node.js heap (t3.medium, 4 GB RAM) | OOM at ~15,000 queued requests | Each queued req ≈ 256 KB in-memory |
| Razorpay payment call hold time | 200–2,000 ms | Holds 1 DB connection per call |
| NIC throughput (t3.medium) | ~5 Gbps burst, ~1 Gbps baseline | Shared tenancy — burst limited |

### DB Pool Exhaustion Math

**Formula:**
```
Connections_held = (non_payment_RPS × query_time_s) + (payment_RPS × payment_hold_time_s)
Pool exhausts when connections_held ≥ 100
```

**Assumptions:**
- 85% of requests are non-payment (browse, cart, promo): average DB query time = **25 ms = 0.025 s**
- 15% of requests are payment: average Razorpay hold time = **1,100 ms = 1.1 s** (midpoint of 200–2000 ms)

**Solving for exhaustion RPS:**
```
Let total RPS = R
Non-payment connections held = 0.85R × 0.025 = 0.02125R
Payment connections held      = 0.15R × 1.1   = 0.165R

Total connections held = 0.02125R + 0.165R = 0.18625R

Set equal to 100:
0.18625R = 100
R = 100 / 0.18625
R ≈ 537 RPS   ← pool exhausts here under average payment time
```

**Worst-case (payment hold = 2,000 ms):**
```
Payment connections held = 0.15R × 2.0 = 0.300R
Total = 0.02125R + 0.300R = 0.32125R = 100
R = 100 / 0.32125 ≈ 311 RPS   ← pool exhausts at just 311 RPS
```

**Conclusion:** The DB pool exhausts somewhere between **311 and 537 RPS** — well under 1% of peak demand. Call it **~394 RPS** as a representative midpoint.

---

## Section 3 — The Cascade

### Failure 1 — PostgreSQL Connection Pool Exhaustion
**Severity: CRITICAL**

**Triggers at:** ~394 RPS (range: 311–537 RPS depending on payment latency)

**What users see:**
- All API calls return HTTP 500 or hang indefinitely.
- The app appears frozen — no restaurants load, no cart updates go through.
- Users see a blank screen or "Something went wrong. Please try again."

**What happens internally:**
- All 100 PostgreSQL connections are occupied — 85 by slow browse queries piling up, 15 held open by synchronous Razorpay calls.
- New DB requests queue inside the Node.js connection pool library (e.g., `pg-pool`).
- Queue depth grows unbounded.
- Each queued request retains its HTTP connection and an in-memory buffer.

**What it causes next → triggers Failure 2**

---

### Failure 2 — Node.js Event Loop Saturation
**Severity: CRITICAL**

**Triggers at:** ~12,000–15,000 RPS (or earlier, due to Failure 1 making every request hang)

**What users see:**
- Response times climb from 200 ms → 2 s → 30 s → timeout.
- New connections are accepted by the OS TCP stack but never processed.
- Health check endpoint (`/health`) stops responding — ALB (if it existed) would mark the node down.

**What happens internally:**
- Each pending HTTP request that is waiting on a DB connection holds a callback in the V8 event loop.
- With 100 DB connections occupied and thousands of requests queued, the event loop callback queue fills up.
- Node.js is single-threaded: it cannot process new requests while draining the callback queue.
- CPU spikes to 100% — entirely on context-switching between pending callbacks, not on useful work.
- The process becomes unresponsive. `libuv` can no longer schedule I/O.

**What it causes next → triggers Failure 3**

---

### Failure 3 — Synchronous Payment Call Amplification
**Severity: CRITICAL**

**Triggers at:** ~311 RPS (payment-heavy traffic saturates pool faster)

**What users see:**
- Users who reached checkout are stuck on "Processing payment…" indefinitely.
- Payment either never completes or times out after 30 s, often double-charging if the user retries.
- Razorpay receives the payment request and debits the card but the response never reaches SwiftEats — the order is never confirmed.

**What happens internally:**
- Each synchronous `await razorpay.createOrder()` call holds **one DB connection open** for its full duration (200–2000 ms).
- Under load, Razorpay's own response time increases (they are also seeing a spike from all food-delivery apps during the match).
- Payment calls that would normally take 200 ms now take 1,500–2,000 ms.
- With even 15 concurrent payment requests, all at 2,000 ms hold time: `15 × 2.0 s = 30 connections` consumed by payments alone.
- This leaves only 70 connections for all other traffic — the browse/cart/auth pool exhausts proportionally faster.
- Failed payment responses that do eventually arrive have no healthy DB connection available to write the order record → **data inconsistency**.

**What it causes next → triggers Failure 4**

---

### Failure 4 — Promo Code Race Condition
**Severity: HIGH**

**Triggers at:** The moment two users attempt to redeem the same promo code concurrently — effectively from T+0s

**What users see:**
- Some users successfully apply the 50% promo; the discount appears in the cart.
- Under load, the same promo slot is granted to multiple users simultaneously.
- Users receive a discount that was already redeemed elsewhere — either the order is accepted at the wrong price, or the promo is revoked after payment, causing confusion and chargebacks.

**What happens internally:**
- The promo code validation flow is a classic read-modify-write without a distributed lock:
  ```
  SELECT uses_remaining FROM promos WHERE code = 'WORLDCUP50';
  -- 50 concurrent requests all read uses_remaining = 1
  UPDATE promos SET uses_remaining = uses_remaining - 1 WHERE code = 'WORLDCUP50';
  -- 50 concurrent requests all write uses_remaining = 0
  -- All 50 users get the promo applied
  ```
- Without `SELECT FOR UPDATE` or optimistic locking, the promo is granted to thousands of users who should have been rejected.
- With DB pool exhaustion (Failure 1), the UPDATE often never commits — leaving promo state inconsistent between the app layer and the DB.

**What it causes next:** Financial loss (millions of orders at 50% discount instead of the intended allocation), chargeback risk, and — if the DB does manage to process the UPDATEs — a deadlock scenario where many transactions attempt to update the same promo row simultaneously.

---

### Failure 5 — Static Asset NIC Saturation
**Severity: HIGH**

**Triggers at:** ~8,000–10,000 concurrent users actively browsing (loading images)

**What users see:**
- Restaurant images, banners, and food photos fail to load — broken image icons everywhere.
- The app feels visually broken even if the API were responding.
- Page load times increase dramatically as the browser waits for images that never arrive.

**What happens internally:**
- Every restaurant logo, food photo, and promotional banner is served directly by the same Node.js process on the same IP.
- A typical home feed loads 20–40 images averaging 80 KB each → **~2.4 MB of image data per user**.
- At 10,000 concurrent users: `10,000 × 2.4 MB = 24 GB` of outbound data — far exceeding the NIC's sustained throughput.
- The Node.js process's bandwidth is entirely consumed by image streaming, leaving no capacity for API responses.
- Because Node.js streams images synchronously from disk through the same event loop, image serving contends directly with API request processing — each `fs.createReadStream()` call occupies the event loop.

**What it causes next:** Even users who could be served (their requests are small JSON API calls) time out because the NIC and event loop are saturated with image bytes.

---

## Section 4 — The Timeline

```
T+0s       Notification batch send begins. 180M push notifications dispatched
           from the marketing platform.

T+0s–30s   Notification delivery ramp-up. iOS/Android devices receive and
           display the notification. No app traffic yet — users are reading
           the banner.

T+30s      Users begin tapping. First ~1M users open the app simultaneously.
           Traffic ramps from baseline (~50 RPS) toward spike.

T+45s      RPS crosses 394. PostgreSQL connection pool fully exhausted.
           All new DB requests begin queuing in pg-pool. Response times
           jump from 180ms → 3s.

T+50s      Node.js callback queue starts backing up. CPU hits 100%.
           The /health endpoint begins timing out.

T+55s      First wave of HTTP 500 errors visible to users. ~2M concurrent
           users see "Something went wrong."

T+60s      RPS peaks at ~8,000–12,000 (system is now rejecting most new
           connections at the OS TCP layer — SYN queue overflow).
           Static asset requests pile up — NIC bandwidth fully consumed
           by partial image transfers.

T+1m 10s   Node.js process heap approaches 4 GB. Each queued request
           holds ~256 KB in memory. ~15,000 queued requests = OOM threshold.

T+1m 20s   Node.js process crashes with OOM kill. The single server is now
           completely down. All 14M users attempting to use the app get
           connection refused.

T+1m 20s   Payment calls that were in-flight during the crash never receive
           a response. Razorpay has debited ~50,000 cards. SwiftEats has
           no order records for these transactions.

T+2m       On-call engineer receives PagerDuty alert (if monitoring exists).
           More likely: customer support tickets and social media complaints
           are the first signal.

T+5m       Engineer attempts to restart the Node.js process. It starts but
           immediately crashes again — traffic is still ~5,000 RPS and the
           DB pool exhausts within seconds.

T+8m       Engineer attempts to restart PostgreSQL to clear connections.
           PostgreSQL restarts successfully. Node.js reconnects but crashes
           again within 30 seconds.

T+15m      Engineer considers scaling up the EC2 instance. Realizes there
           is no AMI snapshot configured for rapid relaunch. Manual instance
           resize begins (requires stop → resize → start: ~8 minutes).

T+23m      Larger instance (t3.xlarge) is online. Node.js process starts.
           System handles ~2,000 RPS before DB pool exhausts again. Still
           crashes. Root cause not yet identified as the DB pool.

T+30m      Second engineer joins. They identify pg-pool queue depth in logs.
           Temporary fix: increase `max_connections` in PostgreSQL config
           to 500 and restart PostgreSQL.

T+35m      PostgreSQL restarts. Node.js process stays up. Basic API responses
           resume. Response times are 4–8s (still slow — no cache, cold DB).

T+40m      Promo code race condition discovered: 2.3M users have been granted
           the 50% promo. Finance team alerted.

T+45m      System is partially functional but degraded. ~40% of users can
           place orders. Payment success rate is 60% (Razorpay errors due
           to duplicate calls).

T+1h       Engineering team deploys a hotfix: disables the promo code
           entirely to stop financial bleed. 80% of users can now complete
           orders. Response times settle at 2–3s.

T+1h 30m   Traffic naturally begins declining as the World Cup match starts
           and users are watching, not ordering. RPS drops to ~3,000.

T+2h       System fully recovers. Response times back to ~300ms. Post-mortem
           meeting scheduled. Finance team begins reconciling ~50,000
           orphaned payment transactions.

T+2h+      Total orphaned payment reconciliation takes 3 days. Promo budget
           overrun: ₹47 crore in unauthorized discounts. Chargeback process
           for 50,000 users begins.
```
