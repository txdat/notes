# Matching Engine + Ledger — Execution Plan

> Sprint-by-sprint breakdown of [[matching-engine-ledger]] (the *what*).
> This note is the *order*: what to learn, what to build, and how you know a
> step is done. Part of [[banking-trading backend engineer]].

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

### S0.1 — Multi-module repo

- **Learn:** Maven multi-module; hexagonal architecture (ports & adapters);
  NestJS → Spring mapping
- **Build:**
  - Modules: `domain` (pure Java, no Spring) · `application` (use cases, ports)
    · `adapter-postgres` · `adapter-web` · `adapter-kafka` (empty for now) ·
    `bootstrap` (Spring Boot main)
  - ArchUnit test: `domain` must not depend on `org.springframework..` or
    `jakarta.persistence..`
- **Done when:** `mvn verify` green; adding a Spring import into `domain` breaks
  the build.
- **Trap:** putting JPA annotations on domain classes "to save time". Keep domain
  objects and JPA entities separate; map between them in the adapter.

### S0.2 — PostgreSQL, Flyway, Testcontainers

- **Learn:** Flyway versioned migrations; Testcontainers basics
- **Build:**
  - `docker-compose.yml` with PostgreSQL 16
  - `V1__init.sql` (empty schema is fine)
  - One integration test that boots a real PostgreSQL via Testcontainers and
    checks Flyway ran
- **Done when:** the test passes on a clean machine with only Docker installed.
- **Trap:** H2 "for speed". H2 is not PostgreSQL; locking and isolation tests
  against it prove nothing.

### S0.3 — CI

- **Build:** GitHub Actions running `mvn verify` (Testcontainers works on the
  default Ubuntu runner); badge in README
- **Done when:** a PR shows a green check.

---

## Stage A — Ledger (Months 3–9)

### A1 — Money and double-entry in pure Java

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

### A2 — Schema and persistence

- **Learn:** [[heap-file-layout]] (light), JPA entity mapping, `NUMERIC(38,18)`
- **Build:**
  - `V2__ledger.sql`: `accounts`, `transactions`, `entries` (from the design
    note)
  - JPA entities + repository adapter implementing the `application` port
  - **ADR-001:** NUMERIC, not floating point
- **Done when:** adapter test saves a transaction and reads its entries back on
  real PostgreSQL.

### A3 — Transfer use case + API

- **Learn:** `@Transactional` AOP proxy — why a same-class call bypasses it;
  rollback rules (checked vs unchecked exceptions)
- **Build:**
  - `POST /transfers {from, to, amount, currency}`
  - `GET /accounts/{id}/balance` = `SUM(amount)` (derived, never stored)
  - After every integration test, run the "sums to zero" SQL check from the
    design note
- **Done when:** transfer works end to end; invariant query returns zero rows.
- **Trap:** writing a test that "proves" `@Transactional` works while calling the
  method from inside the same bean. Write one test that demonstrates the bypass
  on purpose — it is an interview answer.

### A4 — Idempotency

- **Learn:** why "check if key exists, then insert" races; UNIQUE constraint as
  the arbiter
- **Build:**
  - `Idempotency-Key` header → `transactions.idempotency_key UNIQUE`
  - On `DataIntegrityViolationException` for that constraint: return the
    original result
  - Same key + **different** payload → `422`
- **Done when:** a test fires 2 concurrent requests with the same key → exactly
  one transaction in the DB, both callers get the same response.

### A5 — Concurrency, pessimistic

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

### A6 — Concurrency, optimistic

- **Learn:** JPA `@Version`; retry with backoff; why retries amplify under
  contention
- **Build:**
  - `@Version` on `accounts`; every transfer bumps the version of both
    accounts (forces a write even though the balance is derived)
  - Retry on `OptimisticLockException`, max N attempts, jittered backoff
  - Strategy switch via config, so A7 can benchmark both
- **Done when:** the A5 test is green under the optimistic strategy too.

### A7 — Locking benchmark

- **Learn:** pgbench custom scripts (`-f`), JMH basics
- **Build:**
  - Two scenarios: **hot account** (everyone hits one account) vs **uniform**
    (random over 10k accounts)
  - Threads 1 / 2 / 4 / 8 / 16 × both strategies → throughput + p99
  - `docs/bench/locking.csv` + a chart
  - **ADR-003:** which strategy, with the crossover point and *why* it's there
- **Done when:** you can say "optimistic wins until ~X clients under
  contention Y, because…" with your own numbers.

### A8 — Isolation and write skew

- **Learn:** [[isolation-levels]]; Berenson et al. (1995)
- **Build:**
  - A rule that spans two rows, e.g. "joint accounts A + B must not go
    negative combined"
  - Two-session test showing write skew at `REPEATABLE READ`
  - Show `SERIALIZABLE` rejects it (serialization failure → retry)
  - **ADR-004:** chosen isolation level and what it does *not* protect against
- **Done when:** the write-skew test is red at RR and green at SERIALIZABLE.

### A9 — Failure tests

- **Learn:** Toxiproxy (Testcontainers module); what "atomic" means at crash time
  — [[wal-and-recovery]]
- **Build:**
  - DB connection cut mid-transaction → no partial entries
  - DB container killed and restarted → invariant still holds
  - 100k random transfers, then the invariant check
- **Done when:** the Stage A test matrix rows for these are green in CI.

### A10 — Balance snapshots (only after measuring)

- **Learn:** [[indexes-and-explain]], [[query-optimization]]
- **Build:**
  1. Load 1M entries onto one account; measure `GET balance` latency and
     `EXPLAIN (ANALYZE, BUFFERS)`
  2. Add `balance_snapshots` + "snapshot + delta since `last_entry_id`"
  3. Measure again
  - **ADR-002:** derived vs cached vs snapshot+delta, with both numbers
- **Done when:** before/after latency and both EXPLAIN plans are committed.
- **Trap:** building snapshots before step 1. The measurement *is* the story.

### A11 — Outbox → Kafka

- **Learn:** [[kafka]] — idempotent producer, `acks=all`; `FOR UPDATE SKIP
  LOCKED`; dual-write problem
- **Build:**
  - `outbox` table; the transfer writes entries **and** the outbox row in one
    transaction
  - Poller: `SELECT … WHERE published_at IS NULL ORDER BY id LIMIT 100 FOR
    UPDATE SKIP LOCKED` → publish → mark
  - Kafka in docker-compose (KRaft mode, no ZooKeeper)
  - **ADR-005:** outbox over dual-write; at-least-once consequence
- **Done when:** every committed transfer appears in the topic; a rolled-back
  one never does.

### A12 — Idempotent consumer + observability

- **Learn:** consumer groups, offsets, rebalancing; correlation IDs
- **Build:**
  - Sample consumer with a `processed_events(event_id PK)` dedup table
  - Test: crash the app between publish and mark → event delivered twice →
    consumer applies it once
  - JSON logs (Logback + logstash encoder), correlation ID propagated HTTP →
    DB → Kafka header; Micrometer + Prometheus metrics (transfers/sec, outbox lag)
- **Done when:** the "app crash mid-outbox" test is green and you can follow one
  request's correlation ID across all logs.

### A13 — Saga

- **Learn:** saga orchestration vs choreography (microservices.io); holds /
  reservations in a ledger
- **Build:**
  - Second service, e.g. `booking`: reserve funds (HOLD account) → confirm
    booking → capture; on failure → release hold
  - Pick orchestration (easier to test and explain) and write why
- **Done when:** happy path works across both services via Kafka.

### A14 — Saga failures + PostgreSQL ops → **v1.0 release**

- **Learn:** [[partitioning]], `pg_stat_statements`, [[autovacuum]] (light)
- **Build:**
  - Inject failure at each saga step → clean compensation; 10k ops → zero
    leaked holds
  - Partition `entries` by month; verify partition pruning in EXPLAIN
  - `pg_stat_statements`: fix the top-5 slowest queries, before/after
  - README for Stage A: problem, diagram, decisions, benchmark tables
  - Tag `v1.0-ledger`
- **Done when:** a stranger can `docker-compose up` and run the tests in under 5
  minutes. **From here the ledger alone is a complete interview story.**

---

## Stage B — Matching Engine (Months 10–15)

### B1 — Naive order book

- **Learn:** price-time priority; how a limit order book works (W. K. Selph,
  "How to Build a Fast Limit Order Book")
- **Build:**
  - `TreeMap<Price, ArrayDeque<Order>>` per side; limit orders; matching loop
    from the design note; emits `TradeExecuted`
  - Prices as `long` ticks, not `BigDecimal` — convert at the boundary
- **Done when:** tests for price-time priority and partial fills across levels
  are green.

### B2 — Market orders, cancel, edge cases

- **Build:**
  - Market order; cancel by id (naive O(n) removal is fine here)
  - Edge cases from the design test matrix; **ADR-010** self-trade policy
  - **Keep this naive book forever as the test oracle:** replay 1M random
    orders through both naive and optimized books, assert identical trades and
    final state
- **Done when:** the 1M random replay runs in CI (smaller N in CI is fine).

### B3 — Measurement harness + baseline

- **Learn:** JMH pitfalls (dead-code elimination, `Blackhole`, warmup); Gil Tene,
  "How NOT to Measure Latency" (coordinated omission)
- **Build:**
  - JMH microbenchmarks for insert / cancel / match
  - End-to-end harness recording into HdrHistogram at a fixed offered rate
  - Baseline p50 / p99 / p99.9 / max → `docs/bench/engine.csv`
- **Done when:** the baseline row exists. Every later sprint adds a row.

### B4 — The seam: settlement into the ledger

- **Build:**
  - Engine → in-process queue → settlement writer → ledger transaction with
    `idempotency_key = trade_id` (entries per the design note: cash, asset,
    fee)
  - Asset accounts (`currency` holds the asset code)
  - Conservation test: total cash and total asset unchanged after N trades
    (fees included)
- **Done when:** replaying the same trades settles each exactly once.

### B5 — Backpressure and failure

- **Learn:** bounded queues, backpressure strategies (block / drop / reject
  upstream); LMAX architecture (Martin Fowler) — input journal + replay
- **Build:**
  - Decide what happens when settlement lags: **ADR-009**
  - Kill settlement mid-batch → restart → no double-settle, no lost trade
  - **ADR-008:** why the engine doesn't write to the DB — and how it recovers
    after its own crash (journal inputs, replay to rebuild the book). Expect
    this question in every interview.
- **Done when:** the kill test is green.

### B6 — Optimization 1: zero allocation

- **Learn:** JFR allocation profiling, `-Xlog:gc`, escape analysis
- **Build:** object pool for order nodes; reuse event objects; no boxing on the
  hot path
- **Done when:** JFR shows ~0 allocation on the hot path in a sustained run; new
  bench row.

### B7 — Optimization 2: data structures

- **Build:**
  - Tick-indexed price-level array + cached best bid/ask
  - Intrusive doubly-linked list per level → O(1) cancel
  - Agrona `Long2ObjectHashMap` for order id → node
  - **ADR-006:** tick array vs tree (memory vs price range)
- **Done when:** oracle replay still identical; new bench row.

### B8 — Optimization 3: single-threaded core + Disruptor

- **Learn:** LMAX Disruptor (ring buffer, sequence barriers, wait strategies)
- **Build:** Disruptor as the inbound queue; engine thread owns all state, no
  locks; **ADR-007**
- **Done when:** new bench row; explain the wait strategy you chose and its CPU
  cost.

### B9 — Optimization 4: cache lines

- **Learn:** false sharing; JOL (Java Object Layout); `@Contended` needs
  `-XX:-RestrictContended`
- **Build:** pad hot fields; verify layout with JOL; measure before/after
- **Done when:** JOL output + bench row committed.

### B10 — Profiling and GC

- **Learn:** async-profiler; G1 vs ZGC pause model
- **Build:**
  - Flame graph → fix the top item → flame graph again
  - Same run under G1, ZGC, and Epsilon GC (Epsilon proves no allocation —
    with zero allocation it never runs out of heap)
- **Done when:** before/after flame graphs + GC comparison table committed.

### B11 — Hardening → **v2.0 release**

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

| Concept | Needed at | Source | Note |
| --- | --- | --- | --- |
| Hexagonal, Maven modules, ArchUnit | S0.1 | ArchUnit docs | |
| `BigDecimal`, double-entry | A1 | — | |
| `@Transactional` proxy | A3 | Spring docs, "Transaction Management" | [[spring]] |
| MVCC, row locks | A5 | Rogov Ch. 1–2 | [[mvcc]] |
| `@Version`, retries | A6 | Hibernate docs | |
| Isolation, write skew | A8 | Berenson 1995; DDIA Ch. 7 | [[isolation-levels]] |
| WAL, crash recovery | A9 | Rogov Ch. 9 | [[wal-and-recovery]] |
| EXPLAIN | A10 | — | [[indexes-and-explain]] |
| Kafka producer/consumer | A11–A12 | Kafka docs | [[kafka]] |
| Saga, outbox | A11, A13 | microservices.io | |
| Partitioning, pg_stat_statements | A14 | PostgreSQL docs | [[partitioning]] |
| Order books | B1 | Selph blog post | |
| JMH, coordinated omission | B3 | JMH samples; Gil Tene talk | |
| LMAX architecture, Disruptor | B5, B8 | Martin Fowler; Disruptor docs | |
| JFR, allocation | B6 | — | |
| False sharing, JOL | B9 | Drepper (selected) | |
| async-profiler, G1/ZGC | B10 | JVM Anatomy Quarks | |

**Rule:** learn a concept in the sprint that needs it, not before. Reading about
the Disruptor in month 3 is forgotten by month 13.

---

## Progress tracker

| Sprint | Status | Key number / artifact |
| --- | --- | --- |
| S0.1–S0.3 | ☐ | CI badge |
| A1–A4 | ☐ | idempotency test |
| A5–A8 | ☐ | `locking.csv`, crossover point |
| A9–A12 | ☐ | failure matrix green, outbox lag metric |
| A13–A14 | ☐ | **v1.0-ledger** |
| B1–B5 | ☐ | baseline p99, seam kill test |
| B6–B10 | ☐ | `engine.csv` with 5+ rows |
| B11–B12 | ☐ | **v2.0-exchange** |
