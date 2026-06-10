# Incident Runbook — SwiftEats Production

**Audience:** On-call engineers, including first-year engineers woken at 2 AM.  
**Purpose:** Detect, triage, and resolve production incidents in under 30 minutes.  
**Last updated:** See git log.

> **Read this first:** If you are on call and something is broken, go to STEP 2 — TRIAGE immediately. STEP 1 is setup — the alarms should already exist.

---

## STEP 1 — DETECT: CloudWatch Alarms

These alarms must exist in CloudWatch before any incident. If any of them are missing, create them immediately — their absence is itself a P1.

### Alarm 1 — DB Connection Pool Near Limit
| Field | Value |
|---|---|
| **Metric** | `RDS DatabaseConnections` |
| **Threshold** | Warning: > 70 connections; Critical: > 90 connections |
| **Period** | 1 minute |
| **Alert type** | Warning (SNS → Slack #alerts-warning), Critical (PagerDuty) |
| **Why 70?** | At 70/100 connections, the pool is 70% full. You have minutes to act before pool exhaustion. |

### Alarm 2 — EC2 CPU Saturation
| Field | Value |
|---|---|
| **Metric** | `EC2 CPUUtilization` (per instance, and ASG aggregate) |
| **Threshold** | Warning: > 70%; Critical: > 90% for 2 consecutive minutes |
| **Period** | 1 minute |
| **Alert type** | Warning (Slack), Critical (PagerDuty) |
| **Why this matters** | Node.js is single-threaded. 90% CPU means the event loop is saturated and responses are timing out. |

### Alarm 3 — ALB 5xx Error Rate
| Field | Value |
|---|---|
| **Metric** | `ALB HTTPCode_Target_5XX_Count` |
| **Threshold** | Warning: > 1% of requests per minute; Critical: > 5% of requests per minute |
| **Period** | 1 minute |
| **Alert type** | Warning (Slack), Critical (PagerDuty — wake someone up) |
| **Why this matters** | 5xx errors are customer-facing failures. 5% = hundreds of thousands of users getting errors. |

### Alarm 4 — ALB Target Response Time
| Field | Value |
|---|---|
| **Metric** | `ALB TargetResponseTime` (p99) |
| **Threshold** | Warning: > 2s; Critical: > 5s |
| **Period** | 1 minute |
| **Alert type** | Warning (Slack), Critical (PagerDuty) |
| **Why p99?** | Average hides tail latency. p99 > 5s means 1 in 100 users waits 5+ seconds — at 14M users, that is 140,000 broken experiences per minute. |

### Alarm 5 — Redis Cache Miss Rate
| Field | Value |
|---|---|
| **Metric** | `ElastiCache CacheMisses / (CacheHits + CacheMisses)` |
| **Threshold** | Warning: > 20% miss rate; Critical: > 50% miss rate |
| **Period** | 2 minutes |
| **Alert type** | Warning (Slack) |
| **Why this matters** | A spike in cache misses means all those requests are hitting PostgreSQL. 50% miss rate under high traffic is equivalent to removing Redis entirely — the DB will be overwhelmed within minutes. |

### Alarm 6 — SQS Payment Queue Depth
| Field | Value |
|---|---|
| **Metric** | `SQS ApproximateNumberOfMessagesVisible` (payment-queue) |
| **Threshold** | Warning: > 10,000 messages; Critical: > 50,000 messages |
| **Period** | 2 minutes |
| **Alert type** | Warning (Slack), Critical (PagerDuty) |
| **Why this matters** | A growing queue means payment workers are falling behind. At 50k messages, customers placed orders that will not see a payment confirmation for 30+ minutes. |

### Alarm 7 — Node.js Healthy Host Count
| Field | Value |
|---|---|
| **Metric** | `ALB HealthyHostCount` |
| **Threshold** | Critical: < 2 healthy hosts |
| **Period** | 30 seconds |
| **Alert type** | Critical (PagerDuty — immediate) |
| **Why 30 seconds?** | If you are down to 1 host, you are one process crash away from total outage. |

---

## STEP 2 — TRIAGE: Decision Tree

**Time limit: 30 seconds to identify root cause. Follow this tree top to bottom.**

```
START HERE
│
├── Is ALB HealthyHostCount < 2?
│   YES → CRITICAL: You have almost no compute. Go to STEP 3A immediately.
│   NO  → continue
│
├── Is RDS DatabaseConnections > 90?
│   YES → Root cause: DB pool exhaustion. Go to STEP 3B.
│   NO  → continue
│
├── Is EC2 CPUUtilization > 90%?
│   YES → Root cause: Compute saturation. Go to STEP 3A.
│   NO  → continue
│
├── Is ALB 5xx rate > 5%?
│   YES → partial failures. Check:
│   │     → Is Redis CacheMisses > 50%? YES → Go to STEP 3D.
│   │     → Is SQS queue depth > 50k?  YES → Go to STEP 3C.
│   │     → Otherwise → check application logs (Step 3E).
│   NO  → continue
│
├── Is SQS payment queue > 10,000?
│   YES → Payment workers are backing up. Go to STEP 3C.
│   NO  → continue
│
└── ALB response time p99 > 2s but no obvious alarm?
    → Check CloudFront cache hit rate in CloudFront console.
      If hit rate < 85%, CDN invalidation may have wiped the cache. Go to STEP 3D.
```

---

## STEP 3 — RESPOND: Component-Specific Actions

### STEP 3A — Compute Saturation (EC2 CPU > 90%, or healthy hosts < 2)

**What is happening:** Node.js event loops are saturated. Requests are queueing in the kernel TCP buffer.

**Responsible team:** Backend SRE  
**Slack channel:** #incident-response

**Actions (in order):**

1. Manually trigger a scale-out if Auto Scaling has not done so:
   ```bash
   aws autoscaling set-desired-capacity \
     --auto-scaling-group-name swifteats-api-asg \
     --desired-capacity 16 \
     --region ap-south-1
   ```

2. Watch new instances become healthy:
   ```bash
   aws elbv2 describe-target-health \
     --target-group-arn <your-target-group-arn> \
     --region ap-south-1
   ```

3. Confirm CPU drops below 70% within 3 minutes of new instances registering.

4. If a specific instance shows CPU at 100% and is not recovering:
   ```bash
   aws ec2 terminate-instances --instance-ids <instance-id> --region ap-south-1
   ```
   The ASG will replace it automatically.

**Success looks like:** EC2 CPUUtilization < 60% across all instances within 5 minutes. ALB 5xx rate drops to < 1%.

---

### STEP 3B — DB Pool Exhaustion (RDS DatabaseConnections > 90)

**What is happening:** Too many connections to PostgreSQL. New queries are queuing. Node.js processes are hanging waiting for a connection.

**Responsible team:** Database SRE  
**Slack channel:** #incident-response

**Actions (in order):**

1. Check current connection sources in RDS:
   ```bash
   # Connect to PgBouncer or RDS directly
   psql -h <rds-primary-endpoint> -U admin -d swifteats -c \
     "SELECT client_addr, state, count(*) FROM pg_stat_activity GROUP BY 1,2 ORDER BY 3 DESC;"
   ```

2. If idle connections are dominating (state = 'idle'): PgBouncer may have lost pool state. Restart PgBouncer:
   ```bash
   sudo systemctl restart pgbouncer
   # Or for ECS-based PgBouncer:
   aws ecs update-service --cluster swifteats-cluster \
     --service pgbouncer-service --force-new-deployment --region ap-south-1
   ```

3. If active queries are piling up (state = 'active'), check for long-running queries:
   ```bash
   psql -h <rds-primary-endpoint> -U admin -d swifteats -c \
     "SELECT pid, now() - pg_stat_activity.query_start AS duration, query
      FROM pg_stat_activity
      WHERE (now() - pg_stat_activity.query_start) > interval '5 seconds'
      ORDER BY duration DESC;"
   ```

4. Terminate runaway queries (replace `<pid>` with actual PID):
   ```bash
   psql -h <rds-primary-endpoint> -U admin -d swifteats -c \
     "SELECT pg_terminate_backend(<pid>);"
   ```

5. If connections remain near 100 despite the above, temporarily increase the limit (emergency only — this does not fix the root cause, it buys time):
   ```bash
   # Modify RDS parameter group — takes effect on next connection
   aws rds modify-db-parameter-group \
     --db-parameter-group-name swifteats-pg-params \
     --parameters "ParameterName=max_connections,ParameterValue=300,ApplyMethod=pending-reboot" \
     --region ap-south-1
   ```
   Then reboot the RDS instance (causes ~30s downtime):
   ```bash
   aws rds reboot-db-instance --db-instance-identifier swifteats-primary --region ap-south-1
   ```

**Success looks like:** `RDS DatabaseConnections` drops below 60 within 2 minutes. ALB response time p99 drops below 1s.

---

### STEP 3C — Payment Queue Backup (SQS queue depth > 10,000)

**What is happening:** Payment worker instances are not processing the queue fast enough. Orders are confirmed but payment is pending.

**Responsible team:** Payments SRE  
**Slack channel:** #payments-oncall

**Actions (in order):**

1. Check payment worker health:
   ```bash
   aws ecs describe-services --cluster swifteats-cluster \
     --services payment-worker-service --region ap-south-1 \
     --query 'services[0].{running:runningCount,desired:desiredCount}'
   ```

2. Scale up payment workers:
   ```bash
   aws ecs update-service --cluster swifteats-cluster \
     --service payment-worker-service --desired-count 10 --region ap-south-1
   ```

3. Watch the queue depth metric in CloudWatch. It should begin declining within 2 minutes.

4. Check the Dead Letter Queue for failed payments:
   ```bash
   aws sqs get-queue-attributes \
     --queue-url https://sqs.ap-south-1.amazonaws.com/<account>/payment-dlq \
     --attribute-names ApproximateNumberOfMessages --region ap-south-1
   ```

5. If DLQ has messages: do NOT reprocess automatically. Alert the payments engineering lead. These may be duplicate charges that need manual review.

**Success looks like:** SQS `ApproximateNumberOfMessagesVisible` decreasing at a rate faster than messages are arriving. Queue clears within 30 minutes. DLQ count is 0 or stable.

---

### STEP 3D — Redis Cache Miss Spike (CacheMisses > 50%)

**What is happening:** Redis is either down or the cache was flushed. Every request is hitting PostgreSQL directly, causing DB overload.

**Responsible team:** Backend SRE  
**Slack channel:** #incident-response

**Actions (in order):**

1. Check Redis health:
   ```bash
   aws elasticache describe-cache-clusters \
     --cache-cluster-id swifteats-redis \
     --show-cache-node-info --region ap-south-1 \
     --query 'CacheClusters[0].CacheNodes[0].CacheNodeStatus'
   ```
   Expected output: `"available"`. If `"rebooting"` or `"unavailable"`, wait 2 minutes and recheck.

2. If Redis is available but miss rate is high, the cache was likely flushed (deployment, TTL expiry, or OOM eviction):
   - Check Redis memory: `aws cloudwatch get-metric-statistics` for `FreeableMemory` on the ElastiCache cluster.
   - If memory was exhausted causing evictions, scale up the cache node or increase `maxmemory-policy` to `allkeys-lru`.

3. Cache will warm itself as traffic continues — miss rate should decline within 5 minutes as TTLs populate.
   - If it does not decline: check application logs for Redis connection errors. The app may not be writing to cache.

4. If Redis is completely unavailable (node failure), fail over to replica:
   ```bash
   aws elasticache modify-replication-group \
     --replication-group-id swifteats-redis-rg \
     --primary-cluster-id swifteats-redis-replica-001 \
     --region ap-south-1
   ```

**Success looks like:** `ElastiCache CacheMisses` drops below 20% within 5–10 minutes as the cache warms. RDS connections drop in parallel.

---

### STEP 3E — Application Log Check

If no alarm clearly points to a root cause:

```bash
# Tail application logs from ECS
aws logs tail /swifteats/api --follow --region ap-south-1 | head -100
```

Look for:
- `ECONNREFUSED` → database or Redis is not reachable from app servers
- `TimeoutError` → DB queries or Redis commands are exceeding timeout
- `Heap out of memory` → OOM on a specific instance (terminate it, ASG replaces)
- `RazorpayError` → payment provider is down; alert payments team

---

## STEP 4 — ROLLBACK

### When to Roll Back vs. Scale Forward

| Situation | Action |
|---|---|
| New deployment within the last 2 hours + new error pattern | Roll back application code |
| Traffic spike causing resource exhaustion on existing code | Scale forward (add capacity) |
| DB schema migration caused data errors | **DO NOT ROLL BACK DB** — escalate to DB lead immediately |
| Feature flag can isolate the problem | Disable the feature flag first before rolling back |

### Rolling Back the Application (ECS)

1. Find the previous stable task definition revision:
   ```bash
   aws ecs describe-task-definition \
     --task-definition swifteats-api \
     --region ap-south-1 \
     --query 'taskDefinition.revision'
   ```
   Note the current revision number (e.g., `42`). Previous stable is `41`.

2. Update the service to use the previous revision:
   ```bash
   aws ecs update-service \
     --cluster swifteats-cluster \
     --service swifteats-api-service \
     --task-definition swifteats-api:41 \
     --region ap-south-1
   ```

3. Watch the rollout:
   ```bash
   aws ecs wait services-stable \
     --cluster swifteats-cluster \
     --services swifteats-api-service \
     --region ap-south-1
   ```

4. Confirm new task definition is running:
   ```bash
   aws ecs describe-services \
     --cluster swifteats-cluster \
     --services swifteats-api-service \
     --region ap-south-1 \
     --query 'services[0].taskDefinition'
   ```

> ⚠️ **WARNING — NEVER ROLL BACK THE DATABASE SCHEMA.**  
> Rolling back application code is safe. Rolling back a database migration is not.  
> If a DB migration ran as part of the deployment, the old application code may be incompatible with the new schema — but reverting the schema will cause data loss.  
> If a schema migration is the suspected cause, escalate to the database engineering lead immediately. Do not attempt to reverse a migration without their explicit approval and a verified backup.

---

## STEP 5 — POSTMORTEM TEMPLATE

> Instructions: Fill this in within 48 hours of incident resolution. The goal is a document that someone who was NOT in the incident can read and fully understand. Every section below has instructions in italics — delete the instructions when you fill in the section.

---

**Incident Title:** `[One sentence: what broke and when]`  
**Date:** `[YYYY-MM-DD]`  
**Duration:** `[HH:MM from first alert to full resolution]`  
**Severity:** `[P1 / P2 / P3]`  
**Author:** `[Name of person writing this]`  
**Reviewers:** `[Names of people who reviewed this postmortem]`

---

### Timeline

*List every significant event in chronological order. Include: when the incident started (even if not yet detected), when the first alert fired, when engineers were paged, each action taken, and when the incident was resolved. Use exact timestamps, not relative ones.*

| Time (IST) | Event |
|---|---|
| HH:MM | `[e.g., Notification push sent to 180M users]` |
| HH:MM | `[e.g., First CloudWatch alarm fired: DB connections > 90]` |
| HH:MM | `[e.g., On-call engineer paged]` |
| HH:MM | `[e.g., Root cause identified as X]` |
| HH:MM | `[e.g., Fix deployed: Y]` |
| HH:MM | `[e.g., Incident resolved — all metrics green]` |

---

### Root Cause

*Explain the technical root cause in 2–4 sentences. What was the underlying condition that caused the failure? Be specific — not "the database was slow" but "PgBouncer pool exhaustion because payment calls held connections for 1.5s average while browse traffic was 500 RPS, exceeding the 100-connection limit."*

`[Fill in root cause here]`

---

### Impact

*Quantify the impact. How many users were affected? For how long? What was the revenue impact? Were there any data integrity issues (e.g., orphaned payments, double charges)?*

| Metric | Value |
|---|---|
| Users affected | `[number]` |
| Duration of impact | `[minutes]` |
| Estimated revenue lost | `[₹ amount]` |
| Orphaned transactions | `[count, if any]` |
| Data integrity issues | `[yes/no — describe if yes]` |

---

### What Worked

*List the things that helped during the incident. This might include: alarms that fired correctly, runbook steps that were accurate, team communication, rollback mechanisms that worked as expected. Be honest — if something worked by luck, say so.*

- `[e.g., CloudWatch alarm for DB connections fired 4 minutes before user impact — gave us time to act]`
- `[e.g., ASG scaled out automatically from 4 to 12 instances within 3 minutes of CPU alarm]`

---

### What Did Not Work

*List the things that failed, were missing, or slowed you down. Be specific and non-judgmental — the goal is to fix systems, not blame people.*

- `[e.g., No alarm existed for SQS queue depth — payment backup was discovered by a customer complaint, not monitoring]`
- `[e.g., Runbook Step 3B had the wrong RDS endpoint — cost 8 minutes of confusion]`

---

### Action Items

*Every action item must have an owner (a real person's name, not a team name), a due date, and a clear definition of done. Vague action items like "improve monitoring" are not acceptable — "add CloudWatch alarm for SQS payment-queue depth > 10,000, owner: @engineer-name, due: [date]" is acceptable.*

| # | Action Item | Owner | Due Date | Status |
|---|---|---|---|---|
| 1 | `[Specific action]` | `[@name]` | `[YYYY-MM-DD]` | Open |
| 2 | `[Specific action]` | `[@name]` | `[YYYY-MM-DD]` | Open |
| 3 | `[Specific action]` | `[@name]` | `[YYYY-MM-DD]` | Open |

---

### Lessons Learned

*In 3–5 bullet points, what are the key takeaways from this incident? What would you tell a new engineer joining the team so they understand what to watch out for?*

- `[e.g., Synchronous payment calls are a ticking time bomb during traffic spikes — they must be async]`
- `[e.g., A single DB connection limit is a hard ceiling that no amount of compute can overcome]`
