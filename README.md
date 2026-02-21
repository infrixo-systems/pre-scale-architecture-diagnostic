# Pre-Scale Architecture Diagnostic

A self-guided rubric for evaluating your system's readiness before a scaling phase.

Use this before a major growth push, re-platforming decision, or fundraising round. It helps you identify what breaks first — so you can fix it before growth compounds the problem.

> Designed for seed to Series B teams with a product in production serving real users.

---

## How to Use This

Work through each section and mark each signal as:

- ✅ **Healthy** — no action needed
- ⚠️ **Watch** — monitor; address before next growth phase
- 🔴 **Critical** — fix before scaling; high risk of compounding

Any 🔴 item is a potential incident waiting to happen at 3–5× current load.

---

## 1. Service Boundaries & Coupling

| Signal | Status |
|---|---|
| Teams can ship features independently without coordinating across multiple repos | |
| Service boundaries align with business domains, not technology layers | |
| A single service failure does not cascade into full system outage | |
| You can deploy one service without redeploying others | |
| Inter-service contracts (APIs, events) are versioned and documented | |

**Red flag:** If shipping a feature requires coordinating 3+ teams or repos, you have a distributed monolith — you're paying distributed-systems complexity without getting the speed benefits.

---

## 2. Data Layer

| Signal | Status |
|---|---|
| Each specialised database (Graph, Vector, Search) has a clear, measured justification | |
| You have a single source of truth for critical business entities | |
| Data consistency requirements are explicitly defined per domain | |
| You can explain the top 3 drivers of your database cost | |
| Backup, restore, and failover have been tested under realistic conditions | |

**Red flag:** Multiple specialised databases adopted without measured constraints. Default to Postgres + cache until you hit a specific, measured limit.

---

## 3. Operational Knowledge & Bus Factor

| Signal | Status |
|---|---|
| More than one person can deploy each critical subsystem | |
| Runbooks exist for the top 5 incident types | |
| A new engineer can onboard and deploy within 1 week | |
| On-call rotation does not depend on one person being available | |
| Shadow deployments have been run for critical services | |

**Red flag:** If one person leaving would freeze delivery or slow incident recovery, that's a structural risk — not a people problem.

---

## 4. Observability

| Signal | Status |
|---|---|
| You can identify the root cause of a P1 incident within 30 minutes | |
| Structured logs, metrics, and traces are in place for all critical paths | |
| Alerts fire on symptoms (latency, error rate) not just causes (CPU, memory) | |
| You know your p95 and p99 latency for every customer-facing endpoint | |
| Dashboards exist that a non-author can read without explanation | |

**Red flag:** If debugging relies on log grepping and tribal knowledge, MTTR will increase as you scale. You start shipping defensive code instead of fixes.

---

## 5. Cost & Infrastructure Efficiency

| Signal | Status |
|---|---|
| You can explain the top 3 drivers of your cloud bill | |
| Always-on compute is right-sized (no idle over-provisioned instances) | |
| There are no zombie resources (unused databases, orphaned storage, stale queues) | |
| Spend growth is proportional to usage growth | |
| LLM/AI costs are budgeted per workflow, not treated as a fixed overhead | |

**Red flag:** If cloud spend rises faster than usage and no one can explain the top drivers, you are scaling waste — not just scale.

---

## 6. Deployment & Reliability

| Signal | Status |
|---|---|
| You can deploy and rollback within 15 minutes | |
| Feature flags are used to decouple deploy from release | |
| Load testing has been run at 3–5× current peak traffic | |
| Circuit breakers or graceful degradation exist for critical external dependencies | |
| SLOs (uptime, latency, error rate) are defined and measured | |

**Red flag:** Fragile deploy/rollback cycles and slow incident recovery are early signs of a system that won't survive the next growth phase.

---

## Scoring

Count your signals:

| Result | What it means |
|---|---|
| All ✅ | Foundation is solid. Focus on execution. |
| 1–3 ⚠️ | Manageable. Address before next growth phase. |
| Any 🔴 | High risk. Fix before scaling compounds the problem. |
| 3+ 🔴 | Architecture review strongly recommended before next phase. |

---

## What to Do With the Results

**If you have 1–2 🔴 items:** You likely don't need a full rewrite. A targeted foundation check can identify the fastest path to resolving them.

**If you have 3+ 🔴 items:** The risk compounds with growth. Each deferred fix makes the next one harder. A structured diagnostic with an outside perspective is worth the investment.

**Default next step (free, async):** Share a short overview of your system. We'll review for ~20 minutes and reply with the top 2 risks we see + the next best step.

---

## Related Resources

- 📄 [The Pre-Scale Audit: 5 Signals Your Architecture Won't Survive Growth](https://infrixo.com/insights/risk-radar) — the article behind this diagnostic
- 📄 [Agentic AI in Production: the Reliability Checklist](https://infrixo.com/insights/agentic-ai-production-readiness) — if you're also shipping AI workflows
- 📄 [Agentic AI Production Checklist](https://github.com/infrixo-systems/agentic-ai-production-checklist) — companion repo for AI/agent readiness

---

## About

Maintained by [Infrixo Systems](https://infrixo.com) — boutique technology advisory for architecture, scaling, and agentic AI in production.

If this diagnostic surfaces concerns, start with a free [Foundation Check](https://infrixo.com/start). We'll tell you if a full sprint is actually necessary.

---

*Found this useful? Star the repo — it helps others find it.*
