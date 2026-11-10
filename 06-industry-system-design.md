# List 6: Industry-grade system design (12 niche projects)

These are patterns that real, large systems depend on and that most tutorials skip. Each one is small enough to build locally, but teaches a lesson that is hard to learn any other way.

> **The big idea:** big systems rarely fail because of one big mistake. They fail at the *seams*: where two systems must agree, where one user can hurt another, where a change goes out, where a retry doubles an action. These projects practise the seams.

> **Note on sources:** this list is my own selection of well-known industry patterns, written in my own words. It is not from the reels, and it uses no company's internal material.

## How each project is laid out

| Part | What it tells you |
|---|---|
| **The real problem** | The pain that created the pattern |
| **The pattern** | The idea in plain words |
| **Build small** | A local version you can finish in a weekend or two |
| **Production-grade adds** | What a real system needs on top |
| **Failures to demonstrate** | Break it on purpose, then fix it |
| **Ask of your own system** | Questions to take back to your workplace design reviews |

---

## 1. Transactional outbox 🟡

```mermaid
flowchart LR
  S["Service"] -->|"ONE database transaction"| DB[("Database: orders table + outbox table")]
  R["Relay: reads the outbox"] -->|"1. read new rows"| DB
  R -->|"2. publish event"| B["Message broker"]
  B --> C["Consumer: must handle duplicates"]
  R -.->|"3. mark as sent"| DB
```

*How it works: the event is saved *with* the data, so it can never be lost.*
- **The real problem:** a service saves data *and* publishes an event. If it does both separately, one can succeed and the other fail. Now the database says one thing and the rest of the company hears another. This is the "dual write" problem.
- **The pattern:** save the data and a row in an `outbox` table in **one** database transaction. A separate relay reads the outbox and publishes to the message broker. The event is never lost, because it was saved with the data.
- **Build small:** 1) A service with an `orders` table and an `outbox` table. 2) One transaction writes both. 3) A relay polls and publishes. 4) A consumer processes events. 5) Make the consumer safe for duplicates.
- **Production-grade adds:** change-data-capture instead of polling, ordering per key, outbox clean-up, lag alerts.
- **Failures to demonstrate:** kill the relay mid-publish (you get duplicates, not losses); stop the broker (outbox grows, nothing lost).
- **Ask of your own system:** anywhere we write to a database and then call another service or publish an event, what happens if the second step fails?

## 2. Idempotent payments ledger 🔴

```mermaid
flowchart TD
  A["Transfer request + idempotency key"] --> B{"Key seen before?"}
  B -->|"yes"| C["Return the first result. No new effect"]
  B -->|"no"| D["Start one transaction"]
  D --> E["Write debit entry"]
  E --> F["Write credit entry"]
  F --> G{"Debits = credits?"}
  G -->|"yes"| H["Commit + save key and result"]
  G -->|"no"| I["Roll back. Nothing changes"]
```

*How it works: a repeated request is recognised; the books always balance.*
- **The real problem:** moving money must be exact. A retry must never charge twice, and the books must always balance.
- **The pattern:** double-entry ledger. Every transfer writes two immutable entries (debit and credit) that sum to zero. Balances are *computed* from entries. Every request carries an **idempotency key**, so repeating it returns the first result.
- **Build small:** 1) Tables: accounts, transfers, entries. 2) Store money as whole numbers (cents). 3) One transaction per transfer. 4) Reject a repeated idempotency key with the original answer. 5) A reconciliation job that checks all entries sum to zero.
- **Production-grade adds:** holds and settlements, audit trail, per-account locking strategy, reconciliation against external statements.
- **Failures to demonstrate:** send the same request 100 times in parallel (one effect); crash between debit and credit (neither happens).
- **Ask of your own system:** which of our operations are unsafe to retry, and what stops a double effect?

## 3. Cell-based architecture 🔴

```mermaid
flowchart TD
  U["Users"] --> R["Thin router: user ID decides the cell"]
  R --> A
  R --> B
  R --> C
  subgraph A["Cell A: 33% of users"]
    A1["App"] --> A2[("Database")]
  end
  subgraph B["Cell B: 33% of users"]
    B1["App"] --> B2[("Database")]
  end
  subgraph C["Cell C: broken"]
    C1["App"] --> C2[("Database")]
  end
  style C fill:#fdd,stroke:#c00
```

*How it works: one broken cell leaves the others untouched.*
- **The real problem:** in one big shared system, one bad deploy or one bad customer can take everyone down.
- **The pattern:** split the system into independent **cells**, each a full copy serving a fixed slice of users. A thin router sends each user to their cell. A failure hurts only one cell.
- **Build small:** 1) A tiny app plus its own database, started three times (three cells). 2) A router that maps user ID to cell with a stable rule. 3) Break one cell. 4) Show the other two keep working.
- **Production-grade adds:** deploy to one cell first, cell-level capacity limits, moving a customer between cells, a router that is itself very simple and very reliable.
- **Failures to demonstrate:** a poisoned request that crashes a cell (only a third of users affected); the router failing (why it must be tiny).
- **Ask of your own system:** what is our blast radius if one deployment or one tenant goes wrong?

## 4. Multi-tenant fairness (noisy neighbour) 🟡

```mermaid
flowchart LR
  T1["Tenant A: loud, sends a burst"] --> Q1["Queue A"]
  T2["Tenant B: quiet"] --> Q2["Queue B"]
  T3["Tenant C: quiet"] --> Q3["Queue C"]
  Q1 --> S["Fair scheduler: takes turns"]
  Q2 --> S
  Q3 --> S
  S --> W["Shared worker pool"]
```

*How it works: each tenant waits in its own line, so a loud one cannot starve the rest.*
- **The real problem:** one customer sends a huge burst and everyone else slows down.
- **The pattern:** per-tenant limits, separate queues, and weighted fair scheduling. A busy tenant gets slower; others do not.
- **Build small:** 1) An API with a shared worker pool. 2) Add per-tenant rate limits. 3) Add per-tenant queues served in turn. 4) Load-test with one loud tenant and five quiet ones. 5) Compare quiet tenants' latency before and after.
- **Production-grade adds:** priority tiers, load shedding with clear error codes, per-tenant dashboards, quota changes without a deploy.
- **Failures to demonstrate:** a tenant that retries aggressively on errors (makes it worse); a limit set too low for a legitimate spike.
- **Ask of your own system:** can one team's workload slow another team's? How would we know?

## 5. Zero-downtime database migration 🔴

```mermaid
flowchart LR
  S1["1. Expand: add new column"] --> S2["2. Dual write: old + new"]
  S2 --> S3["3. Backfill in small batches"]
  S3 --> S4["4. Verify: compare old and new"]
  S4 --> S5["5. Switch reads to new"]
  S5 --> S6["6. Stop writing old"]
  S6 --> S7["7. Contract: remove old"]
  S3 -.->|"problem? roll back"| S2
  S5 -.->|"problem? roll back"| S4
```

*How it works: small safe steps, each one reversible.*
- **The real problem:** changing a live database schema with no downtime and a way back.
- **The pattern (expand and contract):** 1) *Expand:* add the new column or table, nothing uses it yet. 2) *Dual write:* new code writes both old and new. 3) *Backfill:* copy old data in small batches. 4) *Verify:* compare old and new. 5) *Switch reads.* 6) *Stop writing old.* 7) *Contract:* remove the old.
- **Build small:** 1) A small app with a database under constant load. 2) Rename a column using the seven steps. 3) Run a load test through the whole change. 4) Practise rolling back at step 3 and step 5.
- **Production-grade adds:** online backfill throttling, shadow reads with mismatch metrics, feature flags per step, lock-time limits.
- **Failures to demonstrate:** a long lock that blocks writes; old and new code running at once (why the steps must be compatible).
- **Ask of your own system:** for our next schema change, can every step be rolled back, and can old and new code run together?

## 6. Progressive delivery with automatic rollback 🟡

```mermaid
flowchart LR
  V["New version"] --> P1["1% of traffic"]
  P1 --> K1{"Errors and speed OK?"}
  K1 -->|"yes"| P2["5%"]
  P2 --> K2{"OK?"}
  K2 -->|"yes"| P3["25%"]
  P3 --> K3{"OK?"}
  K3 -->|"yes"| P4["100%: done"]
  K1 -->|"no"| RB["Automatic rollback"]
  K2 -->|"no"| RB
  K3 -->|"no"| RB
```

*How it works: the release grows only while the numbers stay healthy.*
- **The real problem:** a release that is fine in testing can still hurt real users.
- **The pattern:** send the new version to 1%, then 5%, 25%, 100% of traffic. At each step, compare error rate and speed against a target. If it is worse, roll back automatically.
- **Build small:** 1) Kubernetes (kind) with Argo Rollouts or Flagger. 2) Deploy a sample app. 3) Define the check: error rate and latency from metrics. 4) Release a deliberately bad version. 5) Watch it stop and roll back.
- **Production-grade adds:** analysis windows long enough to be meaningful, separate checks for business metrics, manual pause points for risky services.
- **Failures to demonstrate:** a slow leak that only shows after 20 minutes; a metric with too little traffic to judge.
- **Ask of your own system:** how do we find out a release is bad, and how fast, and who or what rolls it back?

## 7. Distributed rate limiter 🔴

```mermaid
flowchart LR
  C["Clients"] --> A1["App copy 1"]
  C --> A2["App copy 2"]
  C --> A3["App copy 3"]
  A1 --> R[("Shared store: atomic token bucket")]
  A2 --> R
  A3 --> R
  R -.->|"store down?"| D{"Choose on purpose"}
  D --> O["Fail open: allow all"]
  D --> X["Fail closed: block all"]
```

*How it works: every app copy asks the same shared counter.*
- **The real problem:** a limit like "100 requests a minute per user" is easy on one server and hard on twenty.
- **The pattern:** keep the count in a shared fast store (for example Redis, using one atomic script), or let each server keep a local share and sync often. You choose between **exact** and **fast**.
- **Build small:** 1) Token bucket in Redis with an atomic script. 2) Run three app copies. 3) Prove the combined limit holds. 4) Try the local-share version and measure how far it overshoots.
- **Production-grade adds:** hot keys (one very busy user), what to do when the store is down (allow everyone, or block everyone), per-plan limits, headers that tell clients when to retry.
- **Failures to demonstrate:** the shared store going down (decide fail-open or fail-closed on purpose); clock differences between servers.
- **Ask of your own system:** what protects us from one client, and what happens to that protection when its storage fails?

## 8. Saga orchestrator 🔴

```mermaid
sequenceDiagram
  participant O as Coordinator (saved state)
  participant P as Payment
  participant I as Inventory
  participant S as Shipping
  O->>P: 1. Take payment
  P-->>O: done
  O->>I: 2. Reserve stock
  I-->>O: done
  O->>S: 3. Book shipping
  S-->>O: FAILED
  Note over O: Run the undo steps in reverse
  O->>I: Undo: release stock
  O->>P: Undo: refund payment
```

*How it works: if a later step fails, earlier steps are undone in reverse.*
- **The real problem:** one business action spans several services (take payment, reserve stock, book shipping). There is no single database transaction across all of them.
- **The pattern:** a **saga**: a sequence of steps, each with a **compensation** (an undo). A persisted state machine runs the steps; if step 3 fails, it runs the undo for steps 2 and 1.
- **Build small:** 1) Three tiny services. 2) A coordinator that saves its state after each step. 3) Write a compensation for each step. 4) Make every step idempotent. 5) Add timeouts.
- **Production-grade adds:** durable timers, human-approval steps, visibility into stuck sagas, versioning of running workflows. (Tools such as Temporal do this for you; building a small one first teaches why.)
- **Failures to demonstrate:** the coordinator crashing between steps (it resumes); a compensation that itself fails.
- **Ask of your own system:** which of our flows touch more than one system, and what undoes them halfway?

## 9. Software supply chain pipeline 🟡

```mermaid
flowchart LR
  C["Reviewed code"] --> B["CI build"]
  B --> M["Make the bill of materials"]
  B --> G["Sign the image"]
  B --> V["Record who built what"]
  G --> R[("Image registry")]
  R --> K{"Cluster policy: is it signed?"}
  K -->|"yes"| OK["Run it"]
  K -->|"no"| NO["Refuse it"]
```

*How it works: the cluster only runs what the pipeline built and signed.*
- **The real problem:** how do you know that what runs in production is what your team built, from the code you reviewed?
- **The pattern:** at build time create a **software bill of materials** (a list of what is inside), **sign** the image, and record **provenance** (who built it, from what). At deploy time, a cluster policy **refuses** anything unsigned.
- **Build small:** 1) A GitHub Actions workflow that builds an image. 2) Generate the bill of materials. 3) Sign with keyless signing using the workflow's short-lived identity. 4) A Kubernetes admission policy that only admits signed images. 5) Try to deploy an unsigned one.
- **Production-grade adds:** vulnerability gates with exceptions that expire, base-image updates, provenance levels, a break-glass path that is logged.
- **Failures to demonstrate:** an unsigned image rejected; a signed image with a known serious vulnerability blocked by the gate.
- **Ask of your own system:** can anyone push an image to production without going through the pipeline?

## 10. Observability pipeline with cost control 🟡

```mermaid
flowchart LR
  A["Apps: logs and traces"] --> C["Collector"]
  C --> S{"Sample and route"}
  S -->|"errors and slow requests: keep all"| H[("Fast store: recent data")]
  S -->|"normal requests: keep a fraction"| W[("Cheap storage: old data")]
  S -->|"noise"| X["Drop"]
```

*How it works: keep the valuable data, cheaply store or drop the rest.*
- **The real problem:** telemetry bills grow faster than the business, and most of the data is never read.
- **The pattern:** put a collector between your apps and your storage. It **samples** (keeps all errors and slow requests, a fraction of normal ones), **routes** data by value, and **tiers** storage (recent data fast, old data cheap).
- **Build small:** 1) An app that emits traces and logs. 2) OpenTelemetry Collector in the middle. 3) Tail-based sampling: keep errors and slow traces. 4) Send high-value data to one store and the rest to cheap storage. 5) Measure the data volume before and after.
- **Production-grade adds:** per-team budgets, drop policies when the backend is slow, sampling you can explain to engineers, keeping enough data to debug.
- **Failures to demonstrate:** the collector overloaded (what is dropped first?); sampling that hides a rare bug.
- **Ask of your own system:** what share of our telemetry cost is data nobody queried in 30 days?

## 11. Game day and chaos framework 🟡

```mermaid
flowchart TD
  A["1. Define steady state: 99.9% of requests succeed"] --> B["2. State a hypothesis: we survive losing a zone"]
  B --> C["3. Inject the failure"]
  C --> D{"4. Still in safe limits?"}
  D -->|"no"| E["Abort and restore"]
  D -->|"yes"| F["5. Observe and record"]
  E --> G["6. Fix the weakness"]
  F --> G
  G --> A
```

*How it works: a loop of test, learn and fix, with a safety stop.*
- **The real problem:** resilience features that were never tested usually do not work.
- **The pattern:** define **steady state** (for example, "99.9% of requests succeed"), state a **hypothesis** ("we survive losing one zone"), inject the failure, watch, and **abort** if it goes too far.
- **Build small:** 1) A multi-replica app on kind. 2) Define the steady-state check. 3) Kill pods, add network delay, block a dependency. 4) Record what happened. 5) Fix one weakness and run it again.
- **Production-grade adds:** safety limits, automatic abort, scheduled runs in a safe environment, a written record of every finding.
- **Failures to demonstrate:** a "safe" test that causes a real outage (hence the abort rule); a retry storm made worse by your own client settings.
- **Ask of your own system:** when did we last prove our failover works, and what did we learn?
- **In my repos:** pairs with [design 01, multi-region failover](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/system-design/01-multi-region-failover.md).

## 12. Multi-region active-active data 🔴

```mermaid
flowchart LR
  U1["Users near Region A"] --> RA[("Region A database")]
  U2["Users near Region B"] --> RB[("Region B database")]
  RA <-->|"replication, with delay"| RB
  RA --> X{"Same record changed in both?"}
  RB --> X
  X --> H["Home region wins"]
  X --> L["Last write wins: can lose an update"]
  X --> M["Merge: counters and sets"]
```

*How it works: you choose, on purpose, how conflicts are settled.*
- **The real problem:** serving users from several regions at once means two regions may change the same data at the same time.
- **The pattern:** choose a conflict rule. **Home region per user** (each record has one writer region), **last write wins** (simple, can lose updates), or **conflict-free data types** (merge automatically for things like counters and sets).
- **Build small:** 1) Two database nodes with replication delay between them (simulate it). 2) A user updates the same record in both. 3) Implement last-write-wins and see the lost update. 4) Implement a counter that merges correctly. 5) Implement home-region routing.
- **Production-grade adds:** data-residency rules, replication-lag alerts, region-failure behaviour, a clear rule for what may be eventually consistent.
- **Failures to demonstrate:** a network split where both sides accept writes; a clock difference that makes "last" wrong.
- **Ask of your own system:** which data must be exactly right, which can be slightly late, and what do we do when two regions disagree?

---

## Order I would build these in

1. Transactional outbox (small, teaches the core lesson)
2. Progressive delivery (visible results quickly)
3. Zero-downtime migration
4. Idempotent payments ledger
5. Then pick by interest: supply chain, observability, cells, fairness, saga, rate limiter, game day, active-active.
