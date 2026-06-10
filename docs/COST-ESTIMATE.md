# AWS Cost Estimate — SwiftEats Redesigned Architecture

> All prices are AWS us-east-1 On-Demand rates (USD).  
> Source: https://aws.amazon.com/ec2/pricing/on-demand/  
> Monthly hours baseline = 720 h (30 days × 24 h).

---

## Scenario 1 — Baseline (Normal Traffic, Steady State)

Normal traffic assumption: ~500–2,000 RPS sustained. 4 Node.js instances are sufficient.

### EC2 — Node.js API Servers

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| Node.js API instances | 4× t3.medium ($0.0416/hr) | 4 × $0.0416 × 720 | **$119.81** |

### RDS PostgreSQL — Primary

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| RDS Primary | 1× db.r6g.xlarge ($0.48/hr) | 1 × $0.48 × 720 | **$345.60** |
| RDS Storage | 500 GB gp3 ($0.115/GB-mo) | 500 × $0.115 | **$57.50** |

### RDS PostgreSQL — Read Replicas

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| Read Replica 1 | 1× db.r6g.large ($0.24/hr) | 1 × $0.24 × 720 | **$172.80** |
| Read Replica 2 | 1× db.r6g.large ($0.24/hr) | 1 × $0.24 × 720 | **$172.80** |

### ElastiCache Redis

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| Redis cluster | 1× cache.r6g.large ($0.166/hr) | 1 × $0.166 × 720 | **$119.52** |

### Application Load Balancer

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| ALB base cost | $0.008/hr | $0.008 × 720 | **$5.76** |
| ALB LCU cost | ~10 LCU/hr at $0.008/LCU | 10 × $0.008 × 720 | **$57.60** |

> LCU estimate: 1,000 active connections + 1,000 req/s + 1 GB/hr processed = ~10 LCU

### CloudFront CDN

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| Data transfer out | ~5 TB/month × $0.0085/GB | 5,000 GB × $0.0085 | **$42.50** |
| HTTPS requests | ~500M req/mo × $0.0100/10k | 500,000,000 / 10,000 × $0.010 | **$50.00** |

> Baseline image traffic: ~100,000 users/day × 2.4 MB/user = 240 GB/day = ~5 TB/month

### AWS SQS — Payment Queue

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| SQS messages | ~2M orders/month × 3 msg/order | 6M msg × $0.40/1M | **$2.40** |

> First 1M messages/month free; remainder at $0.40/1M

### Payment Worker EC2

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| Payment workers | 2× t3.small ($0.0208/hr) | 2 × $0.0208 × 720 | **$29.95** |

### PgBouncer EC2

| Item | Detail | Calculation | Monthly Cost |
|---|---|---|---|
| PgBouncer instance | 1× t3.small ($0.0208/hr) | 1 × $0.0208 × 720 | **$14.98** |

---

### Baseline Monthly Total

| Category | Cost |
|---|---|
| EC2 — Node.js API (4× t3.medium) | $119.81 |
| EC2 — Payment Workers (2× t3.small) | $29.95 |
| EC2 — PgBouncer (1× t3.small) | $14.98 |
| RDS Primary (db.r6g.xlarge) | $345.60 |
| RDS Storage (500 GB gp3) | $57.50 |
| RDS Read Replica 1 (db.r6g.large) | $172.80 |
| RDS Read Replica 2 (db.r6g.large) | $172.80 |
| ElastiCache Redis (cache.r6g.large) | $119.52 |
| ALB (base + LCU) | $63.36 |
| CloudFront (transfer + requests) | $92.50 |
| SQS (payment messages) | $2.40 |
| **BASELINE MONTHLY TOTAL** | **$1,191.22** |

---

## Scenario 2 — Peak Event (World Cup Night, 4-Hour Surge Window)

Auto Scaling scales Node.js from 4 → 20 instances for the 4-hour peak window.  
Additional CloudFront surge from 14M users hitting the app in 60 seconds.

### Additional EC2 Instances (Scaled Up)

| Item | Detail | Calculation | Event Cost |
|---|---|---|---|
| Extra Node.js instances | +16× t3.medium above baseline | 16 × $0.0416 × 4 hrs | **$2.66** |

### CloudFront Surge Transfer

| Item | Detail | Calculation | Event Cost |
|---|---|---|---|
| Surge image traffic | 14M users × 2.4 MB = 33.6 TB in 4 hrs | 33,600 GB × $0.0085/GB | **$285.60** |
| Surge HTTPS requests | 14M users × 8 calls = 112M requests | 112,000,000 / 10,000 × $0.010 | **$112.00** |

> Note: ~92% of these requests are cache hits served from the edge. Only ~8% reach origin.
> The CDN absorbs ~30.9 TB of image transfer that would otherwise have killed the NIC.

### SQS Peak Messages

| Item | Detail | Calculation | Event Cost |
|---|---|---|---|
| Peak payment messages | ~500k orders × 3 msgs in 4 hrs | 1.5M × $0.40/1M | **$0.60** |

### RDS I/O Surge (gp3 is provisioned IOPS — no extra cost during burst)

No additional cost — gp3 storage is not I/O billed separately.

---

### Peak Event Extra Cost (4-Hour Window)

| Category | Cost |
|---|---|
| Extra 16× t3.medium Node.js (4 hrs) | $2.66 |
| CloudFront surge data transfer (+33.6 TB) | $285.60 |
| CloudFront surge requests (+112M) | $112.00 |
| SQS peak messages | $0.60 |
| **PEAK EVENT EXTRA COST** | **$400.86** |

---

### Monthly Cost With One Peak Event

```
$1,191.22 (baseline)  +  $400.86 (World Cup night)  =  $1,592.08 / month
```

---

## Business Justification

### Revenue Loss Without This Architecture

Per the scenario brief: **₹4.2 crore per minute** in lost revenue during an outage.

The monolith outage lasted approximately **45 minutes** from first crash to partial recovery:

```
Revenue lost = ₹4.2 crore/min × 45 min = ₹189 crore
             ≈ $22,680,000 USD (at ₹83.5/USD)
```

### Infrastructure ROI

```
Annual infrastructure cost (with one monthly peak event):
  $1,592.08 × 12 = $19,105 / year

Single World Cup outage cost:
  $22,680,000 (revenue) + reconciliation + chargebacks + reputation damage

ROI = ($22,680,000 - $19,105) / $19,105 = 1,187x return on first event alone
```

The redesigned architecture costs **$19,105 per year** to run.  
A single 45-minute outage costs **$22.7 million** in lost revenue — 1,187 times the annual infrastructure bill.

This is not a marginal improvement. The infrastructure cost is a rounding error compared to the revenue at stake. Every rupee spent on Redis, read replicas, and CloudFront pays for itself in the first 5 seconds of a prevented outage.

Additionally, the ₹47 crore in unauthorized promo discounts (from the race condition) and the 50,000-transaction payment reconciliation effort represent costs that dwarf the entire year of AWS infrastructure spending.

**The question is not whether SwiftEats can afford this architecture. The question is whether they can afford not to have it.**
