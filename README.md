# SwiftEats Incident Analysis

A forensic breakdown of how a food-delivery monolith collapses under World Cup traffic — and the multi-tier AWS architecture that prevents it.

---

## The Scenario

**Event:** India vs Pakistan World Cup Final, 8 PM IST.  
**Promo:** 50% off all orders, pushed to 180 million users.  
**Expected traffic:** ~14 million users open the app within 60 seconds.  
**The system:** A single Node.js process, one PostgreSQL instance with `max_connections = 100`, no cache, no CDN, no load balancer.

The database connection pool exhausts at **~394 RPS** — a tiny fraction of the 1.92 million RPS demand. The system never had a chance.

---

## Documents

| Document | What It Contains |
|---|---|
| [FAILURE-CASCADE.md](docs/FAILURE-CASCADE.md) | Traffic math, component capacity limits, 5 failure modes with exact RPS triggers, and a minute-by-minute incident timeline from T+0s to T+2h |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Annotated ASCII diagram of the monolith with failure callouts, full redesigned multi-tier architecture diagram, and a justification table for every new component |
| [COST-ESTIMATE.md](docs/COST-ESTIMATE.md) | Line-item AWS cost estimate for baseline and World Cup peak, with actual instance types and real hourly rates, ending with an ROI calculation against ₹4.2 crore/minute outage cost |
| [RUNBOOK.md](docs/RUNBOOK.md) | 5-step incident response guide: CloudWatch alarms, a 30-second triage decision tree, component-specific CLI remediation steps, rollback procedure, and postmortem template |

---

## Key Findings

- **The DB pool exhausts at ~394 RPS.** With 14 million users clicking in 60 seconds, the theoretical peak is 1.92 million RPS. The system collapses at 0.02% of that demand.

- **Synchronous Razorpay calls are the force multiplier.** Each payment holds a DB connection for 200–2,000 ms. At peak payment traffic, 15 concurrent calls at 2s each consume 30 of the 100 connection slots — starving every other query.

- **The promo code race condition runs from T+0s.** Without row-level locking, 50 concurrent reads all see `uses_remaining = 1` and all apply the discount. The result: ₹47 crore in unauthorized discounts in a single night.

- **The fix costs $19,105/year.** A single 45-minute outage costs $22.7 million in lost revenue. The infrastructure ROI is 1,187× on the first prevented incident.

- **Static assets killed the API.** With no CDN, every restaurant logo and food photo was served by the same Node.js process on the same NIC. Image bandwidth fully consumed the network interface, starving API responses.

---

## Architecture Overview

The redesigned system routes 92% of traffic to CloudFront edge caches before it reaches origin. An Application Load Balancer distributes the remaining traffic across an Auto Scaling group of Node.js instances (4–20 based on CPU). Redis handles session data, menu caches, and promo counters with atomic INCR/DECR to eliminate the race condition. PgBouncer multiplexes thousands of app connections onto 90 real PostgreSQL connections. Payment calls are decoupled entirely via SQS — Node.js queues the payment and returns 202 immediately; a separate worker service handles the Razorpay call asynchronously.

---

## Tech Stack Context

This analysis covers a system built on **Node.js** (Express), **PostgreSQL**, **Redis**, and deployed on **AWS** (EC2, RDS, ElastiCache, ALB, CloudFront, SQS). The failure modes and redesign patterns are applicable to any high-traffic event-driven application that uses a relational database and synchronous external API calls.
