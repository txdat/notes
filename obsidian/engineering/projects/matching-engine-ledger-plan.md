# Matching Engine + Ledger — Execution Plan

> Sprint-by-sprint breakdown of [[matching-engine-ledger]] (the *what*).
> This note is the *order*: what to learn, what to build, and how you know a
> step is done. Part of [[banking-trading backend engineer]].
>
> Exact contracts live in the `exchange-ledger` repo:
> `docs/architecture/0_matching-engine-ledger.html`. **DC-n** below is that
> document's implementation plan for the sprint. Tick work off in the
> [[#Process checklist]].

---

## How to use this plan

**Sprint = 2 weeks ≈ 10 hours** of flagship time (Saturday 5h × 2). At the
16h/week floor a sprint may stretch to 3 weeks — that is fine, the order matters
more than the calendar.

**Every Saturday session:**

| Block | Time | What |
| --- | --- | --- |
| Learn | ~1h | Only the "Learn" items of the current sprint. Nothing ahead. |
| Build | ~3.5h | Write the failing test first, then the code |
| Record | ~0.5h | Commit (English), update ADR / bench table, write next session's first task |

**Every sprint has the same shape:**

- **Learn** — the minimum theory needed for this sprint, and nothing more
- **Build** — concrete tasks
- **Done when** — an observable check. If you can't run it, the sprint isn't done.
- **Trap** — the mistake most people make at this step

**Universal definition of done:** tests green in CI · numbers committed as data
(`docs/bench/*.csv`) · ADR written if a decision was made · commit messages tell
the story.

**Stuck rule:** stuck on the same problem for 2 sessions → write down the
question in one paragraph, simplify the step, move on, come back later. Don't
let one sprint eat a month.

---

## Stage 0 — Skeleton (Months 1–2 · from the Java track hours)

Make the Phase 1 gate project ("Spring Boot + JPA + Flyway + ArchUnit") *be*
this repo's skeleton, so it is not throwaway work.

### S0.1 — Multi-module repo · DC-1

- **Learn:** Maven multi-module; hexagonal architecture (ports & adapters);
  NestJS → Spring mapping
- **Build:**
  - Modules: `ledger-domain` (pure Java, no Spring) · `ledger-application` (use
    cases, ports) · `adapter-postgres` · `adapter-web` · `adapter-kafka` (empty for now) ·
    `bootstrap` (Spring Boot main)
  - ArchUnit test: `ledger-domain` must not depend on `org.springframework..` or
    `jakarta.persistence..`
- **Done when:** `./mvnw verify` green; adding a Spring import into
  `ledger-domain` breaks the build.
- **Trap:** putting JPA annotations on domain classes "to save time". Keep domain
  objects and JPA entities separate; map between them in the adapter.
- **Trap:** generic ports like `save()` / `findById()`. A port is one complete
  operation, such as "post this transfer atomically", or locking leaks out.

### S0.2 — PostgreSQL, Flyway, Testcontainers · DC-1

- **Learn:** Flyway versioned migrations; Testcontainers basics
- **Build:**
  - `docker-compose.yml` with PostgreSQL 19. Check the volume path: images from 18
    on should use `/var/lib/postgresql`, not `…/data`
  - On this machine: start the Podman socket and install a Compose tool first
  - `V1__init.sql` (empty schema is fine)
  - One integration test that boots a real PostgreSQL via Testcontainers and
    checks Flyway ran
- **Done when:** the test passes on a clean machine with only Docker (or Podman)
  installed. Flyway may log an "upgrade Flyway" hint on PostgreSQL 19.
- **Trap:** H2 "for speed". H2 is not PostgreSQL; locking and isolation tests
  against it prove nothing.

### S0.3 — CI · DC-1

- **Build:** GitHub Actions running `./mvnw verify` (Testcontainers works on the
  default Ubuntu runner); badge in README
- **Done when:** a PR shows a green check.

---

## Stage A — Ledger (Months 3–9)

### A1 — Money and double-entry in pure Java · DC-2

- **Learn:** `BigDecimal` traps — `equals` vs `compareTo` (`2.0` ≠ `2.00` under
  `equals`), scale, `RoundingMode`; double-entry bookkeeping basics (debit/credit,
  why every transaction sums to zero)
- **Build:**
  - `Money(BigDecimal amount, Currency currency)` value object; refuse mixing
    currencies
  - `LedgerTransaction` with a list of `Entry(accountId, Money)`; constructor
    rejects anything that doesn't sum to zero per currency
  - Property-based test with **jqwik**: random balanced transactions are
    accepted, random unbalanced ones rejected
- **Done when:** domain tests green with zero Spring on the classpath.
- **Trap:** `new BigDecimal(0.1)` (exact binary value of the double) — use
  `new BigDecimal("0.1")` or `BigDecimal.valueOf`.

### A2 — Schema and persistence · DC-2

- **Learn:** [[heap-file-layout]] (light), JPA entity mapping, `NUMERIC(38,18)`
- **Build:**
  - `V2__ledger.sql`: `accounts`, `transactions`, `entries` (from the design
    note)
  - JPA entities + adapter implementing the `ledger-application` port. IDs assigned
    at insert (`IDENTITY`), never pooled: snapshots in A10 depend on it
  - Basic key claim: `INSERT … ON CONFLICT DO NOTHING` with a prefixed key
  - **ADR-001:** NUMERIC, not floating point
- **Done when:** adapter test saves a transaction and reads its entries back on
  real PostgreSQL.

### A3 — Transfer use case + API · DC-2

- **Learn:** `@Transactional` AOP proxy — why a same-class call bypasses it;
  rollback rules (checked vs unchecked exceptions)
- **Build:**
  - `POST /transfers {from, to, amount, currency}`
  - `GET /accounts/{id}/balance` = `SUM(amount)` (derived, never stored)
  - Only `USER` accounts allowed; unknown account → `404`, invalid input → `400`
  - Demo seeder: funds accounts from one `SYSTEM` account, using `seed:` keys so a
    restart never funds twice
  - After every integration test, run the "sums to zero *per currency*" SQL check
    from the design note
- **Done when:** transfer works end to end; invariant query returns zero rows.
- **Trap:** writing a test that "proves" `@Transactional` works while calling the
  method from inside the same bean. Write one test that demonstrates the bypass
  on purpose — it is an interview answer.

### A4 — Idempotency · DC-3

- **Learn:** why "check if key exists, then insert" races; UNIQUE constraint as
  the arbiter
- **Build:**
  - `Idempotency-Key` header → A2's key claim, made *before* the funds check
  - Key already used: return the original status and body
  - Same key + **different** payload → `422`
- **Done when:** a test fires 2 concurrent requests with the same key → exactly
  one transaction in the DB, both callers get the same response. A retry still
  returns the original result after the account was emptied.
- **Trap:** catching the UNIQUE violation, then running a `SELECT` in the same
  transaction. PostgreSQL has already aborted it.

### A5 — Concurrency, pessimistic · DC-3

- **Learn:** [[mvcc]]; row locks; `SELECT … FOR UPDATE`; deadlocks and lock
  ordering
- **Build:**
  1. **Failing test first:** account holds 10; 50 threads each withdraw 1 →
     observe overdraft (balance < 0). Commit the red test.
  2. Insufficient-funds check
  3. Lock the **account row** (`SELECT id FROM accounts WHERE id = ? FOR
     UPDATE`) before computing `SUM`. The balance is derived, so the account row
     is the lock object.
  4. Lock both accounts in **ascending id order** to avoid deadlock on A→B /
     B→A transfers
- **Done when:** the test is green 100 runs in a row.
- **Trap:** locking only the source account. Test A→B and B→A concurrently.

### A6 — Concurrency, optimistic · DC-3

- **Learn:** JPA `@Version`; retry with backoff; why retries amplify under
  contention
- **Build:**
  - `@Version` on `accounts`; every transfer bumps the version of both
    accounts (forces a write even though the balance is derived)
  - Retry on `OptimisticLockException`, max N attempts, jittered backoff
  - Strategy switch via config, so A7 can benchmark both
- **Done when:** the A5 test is green under the optimistic strategy too.

### A7 — Locking benchmark · DC-3

- **Learn:** pgbench custom scripts (`-f`), JMH basics
- **Build:**
  - Two scenarios: **hot account** (everyone hits one account) vs **uniform**
    (random over 10k accounts)
  - Threads 1 / 2 / 4 / 8 / 16 × both strategies → throughput + p99
  - `docs/bench/locking.csv` + a chart
  - **ADR-003:** which strategy, with the crossover point and *why* it's there
- **Done when:** you can say "optimistic wins until ~X clients under
  contention Y, because…" with your own numbers.

### A8 — Isolation and write skew · DC-3

- **Learn:** [[isolation-levels]]; Berenson et al. (1995)
- **Build:**
  - A rule that spans two rows, e.g. "joint accounts A + B must not go
    negative combined"
  - Two-session test showing write skew at `REPEATABLE READ`
  - Show `SERIALIZABLE` rejects it (serialization failure → retry)
  - **ADR-004:** chosen isolation level and what it does *not* protect against
- **Done when:** the write-skew test is red at RR and green at SERIALIZABLE.

### A9 — Failure tests · DC-3

- **Learn:** Toxiproxy (Testcontainers module); what "atomic" means at crash time
  — [[wal-and-recovery]]
- **Build:**
  - DB connection cut mid-transaction → no partial entries
  - DB container killed and restarted → invariant still holds
  - 100k random transfers, then the invariant check
- **Done when:** the Stage A test matrix rows for these are green in CI.

### A10 — Balance snapshots (only after measuring) · DC-4

- **Learn:** [[indexes-and-explain]], [[query-optimization]]
- **Build:**
  1. Load 1M entries onto one account; measure `GET balance` latency and
     `EXPLAIN (ANALYZE, BUFFERS)`
  2. Add `balance_snapshots` + "snapshot + delta since `last_entry_id`"
  3. Snapshot job: lock one account row, sum, save. Runs on a schedule for
     accounts with enough new entries
  4. Measure again
  - **ADR-002:** derived vs cached vs snapshot+delta, with both numbers
- **Done when:** before/after latency and both EXPLAIN plans are committed;
  snapshot + delta equals the full `SUM` while transfers run; p99 at 1M entries is
  ≤ 2× p99 at 1,000 entries.
- **Trap:** building snapshots before step 1. The measurement *is* the story.

### A11 — Outbox → Kafka · DC-5

- **Learn:** [[kafka]] — idempotent producer, `acks=all`; `FOR UPDATE SKIP
  LOCKED`; dual-write problem
- **Build:**
  - `outbox` table; the transfer writes entries **and** the outbox row in one
    transaction
  - Poller: `SELECT … WHERE published_at IS NULL ORDER BY id LIMIT 100 FOR
    UPDATE SKIP LOCKED` → publish → mark. Poll again at once after a full batch
  - Kafka in docker-compose (KRaft mode, no ZooKeeper), topics with
    `flush.messages=1`
  - **ADR-005:** outbox over dual-write; at-least-once consequence
- **Done when:** every committed transfer appears in the topic; a rolled-back
  one never does.

### A12 — Idempotent consumer + observability · DC-5

- **Learn:** consumer groups, offsets, rebalancing; correlation IDs
- **Build:**
  - Sample consumer with a `processed_events(event_id PK)` dedup table
  - Test: crash the app between publish and mark → event delivered twice →
    consumer applies it once
  - Temporary error (PostgreSQL down) → retry the same record, never skip.
    Undecodable record → dead-letter topic + alert
  - JSON logs (Logback + logstash encoder), correlation ID propagated HTTP →
    DB → Kafka header; Micrometer + Prometheus metrics (transfers/sec, outbox lag)
- **Done when:** the "app crash mid-outbox" test is green and you can follow one
  request's correlation ID across all logs.

### A13 — Saga · DC-6 (may take two sprints)

- **Learn:** saga orchestration vs choreography (microservices.io); holds /
  reservations in a ledger
- **Build:**
  - `booking` module: same process, reaches the ledger only through Kafka; ArchUnit
    forbids ledger imports
  - Reserve funds (HOLD account) → confirm booking → capture; on failure → release
    hold
  - Orchestration; save the saga state *before* sending each command
  - Ledger records one outcome per command and republishes it on a repeat
  - Failures: each step, late confirmation, lost or duplicate reply, restart
    mid-saga, rejected capture/release (flag + one alert)
  - README for Stage A: problem, diagram, decisions, benchmark tables
- **Done when:** happy path works via Kafka; 10k ops with injected failures → zero
  leaked holds.
- **Decide here:** what happens if the app crashes after flagging a stuck saga but
  before alerting (e.g. a periodic report of flagged sagas).

### A14 — PostgreSQL ops → **v1.0 release** · DC-7

- **Learn:** [[partitioning]], `pg_stat_statements`, [[autovacuum]] (light)
- **Build:**
  - Partition `entries` by month: copy, reconcile, swap names. Keep the foreign keys
    and the non-zero check; a job creates partitions three months ahead
  - Verify pruning in EXPLAIN with a *date-range* query (balance queries have no
    date filter, so they won't prune)
  - Repeat A10's latency measurement
  - `pg_stat_statements`: fix the top-5 slowest queries, before/after
  - Tag `v1.0-ledger` once DC-6 and DC-7 are both merged
- **Done when:** a stranger can `docker-compose up` and run the tests in under 5
  minutes. **From here the ledger alone is a complete interview story.**

---

## Stage B — Matching Engine (Months 10–15)

### B1 — Naive order book · DC-8

- **Learn:** price-time priority; how a limit order book works (W. K. Selph,
  "How to Build a Fast Limit Order Book")
- **Build:**
  - `TreeMap<Price, ArrayDeque<Order>>` per side; limit orders; matching loop
    from the design note; emits `TradeExecuted`
  - Prices as `long` ticks, not `BigDecimal` — convert at the boundary
- **Done when:** tests for price-time priority and partial fills across levels
  are green.

### B2 — Market orders, cancel, edge cases · DC-8

- **Build:**
  - Market order; cancel by id (naive O(n) removal is fine here)
  - Edge cases from the design test matrix; **ADR-010** self-trade policy
  - **Keep this naive book forever as the test oracle:** replay 1M random
    orders through both naive and optimized books, assert identical trades and
    final state
- **Done when:** the 1M random replay runs in CI (smaller N in CI is fine).

### B3 — Measurement harness + baseline · DC-8

- **Learn:** JMH pitfalls (dead-code elimination, `Blackhole`, warmup); Gil Tene,
  "How NOT to Measure Latency" (coordinated omission)
- **Build:**
  - JMH microbenchmarks for insert / cancel / match
  - Harness recording into HdrHistogram at a fixed 100k orders/s, from *scheduled*
    queue entry to match complete
  - Baseline p50 / p99 / p99.9 / max → `docs/bench/engine.csv`
- **Done when:** the baseline row exists, labelled "no journal".

### B4 — Order entry and input journal · DC-9 (may take two sprints)

- **Learn:** `fsync`, the OS page cache, and why a failed `fsync` must not be
  retried; LMAX architecture (Martin Fowler) — input journal + replay; bounded
  queues and backpressure
- **Build:**
  - `POST /orders`, `DELETE /orders/{id}`: wait for the outcome, then reply
  - Validation and limits before a sequence is assigned; asset accounts in the
    seeder
  - Checksummed journal, batched `fsync`, `durableSequence`; nothing is released
    above it
  - Recovery: cut the lost tail → copy to a new file → fsync → rename → replay
  - Bounded trade queue: `429` near full, matching pauses when completely full
  - **ADR-008:** why the engine doesn't write to the DB, and how it recovers.
    Expect this question in every interview. **ADR-009:** backpressure
- **Done when:** tests that withhold or fail `fsync`, kill the JVM before `fsync`,
  cut the tail, and leave a hole in it all pass.
- **Trap:** trusting a record because you could read it back. After a crash it may
  exist only in the OS cache.

### B5 — The seam: settlement into the ledger · DC-10 (may take two sprints)

- **Learn:** JDBC batching; group commit
- **Build:**
  - `settlement` module: durable trades → ledger transactions, one key per trade
    (entries per the design note: cash, asset, fee); `FEE` account in the seeder
  - Measure one commit per trade **first** → `docs/bench/settlement.csv`
  - Then many trades per commit over plain JDBC; measure again
  - Overdraft alert, dead letters, stop on a payload mismatch
- **Done when:** kill settlement mid-batch → restart → no double-settle, no lost
  trade; cash and asset totals unchanged; batched rate ≥ 5× the first measurement
  for 5 minutes with no growing backlog.
- **Trap:** a snapshot test with only transfers. Run transfers *and* settlement
  against the same accounts.

### B6 — Optimization 1: zero allocation · DC-11

- **Learn:** JFR allocation profiling, `-Xlog:gc`, escape analysis
- **Build:** first add a naive-book bench row *with the journal running*; every
  optimization is compared with that row. Then object pool for order nodes; reuse
  event objects; no boxing on the hot path
- **Done when:** JFR shows ~0 allocation on the hot path in a sustained run; new
  bench row.

### B7 — Optimization 2: data structures · DC-11

- **Build:**
  - Tick-indexed price-level array (sized by the order price limits) + cached best
    bid/ask
  - Intrusive doubly-linked list per level → O(1) cancel
  - Agrona `Long2ObjectHashMap` for order id → node
  - **ADR-006:** tick array vs tree (memory vs price range)
- **Done when:** oracle replay still identical; new bench row.

### B8 — Optimization 3: single-threaded core + Disruptor · DC-11

- **Learn:** LMAX Disruptor (ring buffer, sequence barriers, wait strategies)
- **Build:** Disruptor as the inbound queue, journal and matching as parallel
  consumers; engine thread owns all state, no locks; **ADR-007**
- **Done when:** B4's and B5's crash and overload tests pass again on the
  Disruptor; new bench row; explain the wait strategy you chose and its CPU
  cost.

### B9 — Optimization 4: cache lines · DC-11

- **Learn:** false sharing; JOL (Java Object Layout); `@Contended` needs
  `-XX:-RestrictContended`
- **Build:** pad hot fields; verify layout with JOL; measure before/after
- **Done when:** JOL output + bench row committed.

### B10 — Profiling and GC · DC-11

- **Learn:** async-profiler; G1 vs ZGC pause model
- **Build:**
  - Flame graph → fix the top item → flame graph again
  - Same run under G1, ZGC, and Epsilon GC (Epsilon proves no allocation —
    with zero allocation it never runs out of heap)
- **Done when:** before/after flame graphs + GC comparison table (with pause
  distributions) committed; p50 < 1 µs, p99 < 10 µs, p99.9 < 50 µs, > 1M orders/s.

### B11 — Hardening → **v2.0 release** · DC-11

- **Build:** README for the full project (both halves, the seam, all tables),
  architecture diagram, all 10 ADRs, fresh-machine `docker-compose up` test
- **Done when:** tag `v2.0-exchange`.

### B12 — Defend it

- **Build:** for each ADR, record a 3–5 min English explanation, then have
  someone (or an AI) cross-examine it. Fix whatever you couldn't answer.
- **Done when:** you can handle every question in the design note's "Questions
  this project answers" without notes.

---

## Stage C — Product layer (optional, after v2.0 or after an offer)

The design note keeps auth, UI, and multi-symbol **out of scope**, on purpose.
A paper-trading arena (virtual money, no cash-out, user leaderboard) can sit on
top of v2.0 later. Don't start it before v2.0. Product work eats backend hours,
and interviewers grade the backend.

---

## Learning map — what to learn, and when

What to understand about each topic, and how to prove it:
[[matching-engine-ledger-learning]].

| Concept | Needed at | Source | Note |
| --- | --- | --- | --- |
| Hexagonal, Maven modules, ArchUnit | S0.1 | ArchUnit docs | [[hexagon]] |
| `BigDecimal`, double-entry | A1 | — | |
| `@Transactional` proxy | A3 | Spring docs, "Transaction Management" | [[spring]] |
| MVCC, row locks | A5 | Rogov Ch. 1–2 | [[mvcc]] |
| Idempotency keys | A4 | — | [[idempotency]] |
| `@Version`, retries | A6 | Hibernate docs | |
| Isolation, write skew | A8 | Berenson 1995; DDIA Ch. 7 | [[isolation-levels]] |
| WAL, crash recovery | A9 | Rogov Ch. 9 | [[wal-and-recovery]] |
| EXPLAIN | A10 | — | [[indexes-and-explain]] |
| Kafka producer/consumer | A11–A12 | Kafka docs | [[kafka]] |
| Saga, outbox | A11, A13 | microservices.io | [[outbox]], [[saga]] |
| Partitioning, pg_stat_statements | A14 | PostgreSQL docs | [[partitioning]] |
| Order books | B1 | Selph blog post | |
| JMH, coordinated omission | B3 | JMH samples; Gil Tene talk | |
| fsync, page cache, journal recovery | B4 | — | [[wal-and-recovery]] |
| Java Memory Model (sharing `durableSequence`) | B4 | — | [[java-memory-model]] |
| JDBC batching, group commit | B5 | PostgreSQL docs | |
| LMAX architecture, Disruptor | B4, B8 | Martin Fowler; Disruptor docs | |
| JFR, allocation | B6 | — | [[jvm-internals]] |
| False sharing, JOL | B9 | Drepper (selected) | |
| async-profiler, G1/ZGC | B10 | JVM Anatomy Quarks | |

**Rule:** learn a concept in the sprint that needs it, not before. Reading about
the Disruptor in month 3 is forgotten by month 13.

---

## Process checklist

### Before the first line of code

- [x] Architecture document reviewed (`ready`)
- [ ] Architecture document approved (`Status: approved`, set by me)
- [ ] Architecture branch pushed, PR merged into `main`
- [ ] Podman socket running, Compose tool installed

### Repeat for every DC

Copy this block into the session note when a plan starts.

- [ ] Every DC it depends on is merged
- [ ] Plan written: `/dev:design-feature`
- [ ] Plan reviewed: `/dev:review-feature`, then approved by me
- [ ] Built, failing test first: `/dev:execute-feature`
- [ ] Code reviewed: `/dev:review-code`
- [ ] Numbers committed in `docs/bench/`, ADR written, if the sprint has any
- [ ] PR opened: `/dev:create-pr`, CI green
- [ ] I can explain the change and its failure cases without notes, and its topics
      are ticked in [[matching-engine-ledger-learning]]
- [ ] PR merged, DC ticked below

### Stage 0 + A — Ledger

- [ ] **DC-1** Skeleton, Flyway, Testcontainers, ArchUnit, CI · S0.1–S0.3
  - [ ] A forbidden import breaks the build
  - [ ] CI badge in the README
- [ ] **DC-2** Ledger core and transfer API · A1–A3 · *needs DC-1*
  - [ ] Zero-sum per currency check returns no rows
  - [ ] Restarting the seeder doesn't fund twice
  - [ ] ADR-001
- [ ] **DC-3** Idempotency, locking, isolation, crash tests · A4–A9 · *needs DC-2*
  - [ ] 50-thread overdraft test green 100 times in a row, both strategies
  - [ ] Retry works after the account was emptied
  - [ ] Write skew shown, then prevented
  - [ ] 100k transfers and DB crash keep zero-sum
  - [ ] `locking.csv` with the crossover · ADR-003 · ADR-004
- [ ] **DC-4** Balance snapshots · A10 · *needs DC-3*
  - [ ] Measured *before* building
  - [ ] Matches the full `SUM` under load; p99 ≤ 2×
  - [ ] ADR-002
- [ ] **DC-5** Outbox, Kafka, consumer, metrics · A11–A12 · *needs DC-3*
  - [ ] Crash between publish and mark → applied once
  - [ ] Rolled-back transfer never published
  - [ ] One correlation ID followed from HTTP to consumer
  - [ ] ADR-005
- [ ] **DC-6** Booking saga · A13 · *needs DC-5*
  - [ ] 10k failure-injected operations, zero leaked holds
  - [ ] Ledger README; quick start under 5 minutes
- [ ] **DC-7** Partitioning and query tuning · A14 · *needs DC-4*
  - [ ] Reconciliation shows no mismatch; pruning confirmed
  - [ ] Top-5 slow queries, before and after
- [ ] **Release `v1.0-ledger`** (DC-1 to DC-7 merged)

### Stage B — Matching engine

- [ ] **DC-8** Naive book and benchmark harness · B1–B3 · *needs DC-1*
  - [ ] 1M random orders replay correctly
  - [ ] `engine.csv` baseline row, no journal
  - [ ] ADR-010
- [ ] **DC-9** Order entry and input journal · B4 · *needs DC-2, DC-8*
  - [ ] Nothing released before its `fsync`
  - [ ] Recovers from a cut tail and from a tail with a hole
  - [ ] Full queue rejects, then pauses, never drops
  - [ ] ADR-008 · ADR-009
- [ ] **DC-10** Trade settlement · B5 · *needs DC-4, DC-5, DC-9*
  - [ ] Kill mid-batch: no double-settled, no lost trades
  - [ ] Cash and asset totals conserved
  - [ ] `settlement.csv`: single, then batched ≥ 5×
- [ ] **DC-11** Low-latency engine · B6–B11 · *needs DC-10*
  - [ ] Bench row: naive book with journal
  - [ ] Bench row: zero allocation
  - [ ] Bench row: tick array + Agrona map · ADR-006
  - [ ] Bench row: Disruptor · ADR-007
  - [ ] Bench row: cache-line padding
  - [ ] Bench row: profiling fix; GC comparison
  - [ ] Same trades and final book as the naive book, 1M orders
  - [ ] DC-9 and DC-10 crash tests pass on the Disruptor
  - [ ] p50 < 1 µs · p99 < 10 µs · p99.9 < 50 µs · > 1M orders/s
  - [ ] Full README; quick start under 5 minutes
- [ ] **Release `v2.0-exchange`**
- [ ] **B12** Every ADR explained out loud and cross-examined

### Numbers I must be able to quote

Fill in from the committed CSVs, never from memory.

| Number | Target | Mine |
| --- | --- | --- |
| Optimistic vs pessimistic crossover | — | |
| Balance p99, 1M vs 1,000 entries | ≤ 2× * | |
| Settlement, batched vs single commit | ≥ 5× * | |
| Engine p50 / p99 / p99.9 | < 1 / 10 / 50 µs | |
| Engine throughput | > 1M orders/s | |

\* The 2× and 5× targets are estimates. Revisit them after the first measurement.
