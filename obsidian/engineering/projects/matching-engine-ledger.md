# Matching Engine + Ledger — Design

> Flagship project for [[banking-trading backend engineer]].
> Step-by-step order: [[matching-engine-ledger-plan]].
> What to learn from it: [[matching-engine-ledger-learning]].
> One repository, two halves, three interview stories.
> Java 25 · Spring Boot 4.2 · PostgreSQL 19 · Kafka (KRaft) · Disruptor · Agrona · JMH · HdrHistogram
>
> **Source of truth:** `docs/architecture/0_matching-engine-ledger.html` in the
> `exchange-ledger` repo. It owns the exact contracts, failure paths and targets.
> This note is the short version and the *why*. If they disagree, the repo wins.

---

## Why this project

| | A banking interviewer asks about | A trading interviewer asks about |
| --- | --- | --- |
| **Ledger** | The whole conversation | Context — where trades settle |
| **Matching engine** | "Interesting, tell me more" | The whole conversation |
| **The seam** | Outbox, exactly-once settlement | Why the hot path never touches a DB |

The seam is the best of the three. It shows you understand the latency/durability
trade-off rather than just knowing two patterns. Most candidates have one half.

The commit history is part of the artifact: correctness first, latency layered on
top. That sequence is itself the argument.

---

## Goal

**Correctness is never traded away. Within that limit, as fast as we can measure.**

- Correctness is pass/fail, and must hold through crashes, retries and overload.
- Performance is a number with a target and a committed benchmark.
- Two designs equally correct and fast? Take the smaller one.

---

## Architecture

```
   Order ──►  ┌───────────────────────┐        ┌──────────────────┐
   (HTTP)     │   MATCHING ENGINE     │ ─────► │  INPUT JOURNAL   │
              │   order book          │        │  batched fsync,  │
              │   one thread, no I/O  │        │  off the hot path│
              │   price-time priority │        └────────┬─────────┘
              └───────────┬───────────┘                 │
                          │ TradeExecuted               │ durableSequence
                          ▼ (bounded queue)             ▼
              ┌─────────────────────────────────────────────────┐
              │   SETTLEMENT: takes only durable trades         │
              │   → double-entry ledger (PostgreSQL, batched)   │
              │   → outbox → Kafka                              │
              └─────────────────────────────────────────────────┘
```

**The core decision:** the matching thread never waits for a disk or a database.
Matching runs ahead, but **no reply and no trade leaves the engine until its input
is on disk**. After a crash, replaying the journal rebuilds the book and produces
the same trades with the same IDs, and the ledger skips the ones it already
settled. Being able to defend that split is the point of the project.

**Shape of the code:** a modular monolith, one process.

| Module | Job |
| --- | --- |
| `ledger-domain` | Money rules in pure Java, no Spring |
| `ledger-application` | Use cases and ports |
| `adapter-postgres` / `adapter-web` / `adapter-kafka` | Hexagonal adapters |
| `matching-engine` | Pure Java core and journal, no Spring, no ledger imports |
| `settlement` | The seam: durable trades → ledger |
| `booking` | Saga; talks to the ledger only through Kafka, no ledger imports |
| `benchmarks` | JMH and HdrHistogram |
| `bootstrap` | Spring Boot main and wiring |

Hexagonal applies to the ledger only. Each port is one complete operation
("post this transfer atomically"), never a generic `save()`, because locks and
transactions are part of the correctness.

---

## Scope

**In scope**
- One trading symbol (BTC/USD)
- Limit orders, market orders, cancel, over HTTP
- Demo accounts seeded at startup from one `SYSTEM` account
- Double-entry ledger with idempotency
- Outbox → Kafka
- Single instance, single process

**Explicitly out of scope** — this project dies if it grows

| Not building | Why |
| --- | --- |
| Auth, user management, UI | Nobody asks about it |
| Multi-instance, consensus, replication | One instance proves the same points |
| Real market data feeds (ITCH/FIX) | Optional stretch, not core |
| Exotic order types (stop, iceberg, FOK) | Limit + market + cancel is the whole lesson |
| Multiple symbols | Adds bookkeeping, teaches nothing new |
| Account / deposit API | Without login, anyone could create money |
| Pre-trade balance check | State to keep in sync with the ledger; overdrafts alert instead |
| Client order IDs | Limit to state: resubmitting after "outcome unknown" can place two orders |
| Journal truncation | Limit to state: restart time grows with history |

Finish depth, not breadth: **provable correctness** and **measured performance**.
A single-symbol book with a real latency histogram beats a half-built exchange
with no numbers.

---

# Stage A — Ledger (Months 3–9)

## Domain model

Three tables carry the whole idea.

```sql
CREATE TABLE accounts (
    id           BIGSERIAL PRIMARY KEY,
    owner_id     BIGINT      NOT NULL,
    currency     CHAR(3)     NOT NULL,
    account_type TEXT        NOT NULL,   -- USER | HOLD | FEE | SETTLEMENT | SYSTEM
    version      BIGINT      NOT NULL DEFAULT 0,   -- optimistic locking
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (owner_id, currency, account_type)
);

CREATE TABLE transactions (
    id              BIGSERIAL PRIMARY KEY,
    idempotency_key TEXT        NOT NULL UNIQUE,
    kind            TEXT        NOT NULL,
    payload_hash    TEXT        NOT NULL,   -- same key, different payload → 422
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE entries (
    id             BIGSERIAL PRIMARY KEY,
    transaction_id BIGINT         NOT NULL REFERENCES transactions(id),
    account_id     BIGINT         NOT NULL REFERENCES accounts(id),
    amount         NUMERIC(38,18) NOT NULL CHECK (amount <> 0),
    created_at     TIMESTAMPTZ    NOT NULL DEFAULT now()
);

CREATE INDEX idx_entries_account ON entries (account_id, id);
CREATE INDEX idx_entries_tx      ON entries (transaction_id);
```

**`NUMERIC`, never `DOUBLE PRECISION`.** `0.1 + 0.2 != 0.3` in binary floating
point. This is the first thing a finance interviewer checks.

### The three rules

**1. Never UPDATE a balance.** Only INSERT entries. A balance is
`SUM(amount)` over an account — *derived state*, not stored state. No lost
updates are possible, and every unit of money is traceable to its origin.

**2. Every transaction sums to zero, per currency.** Money moves; it is not created or
destroyed. This invariant is checkable at any moment:

```sql
-- must return zero rows, always
SELECT e.transaction_id, a.currency, SUM(e.amount)
FROM entries e JOIN accounts a ON a.id = e.account_id
GROUP BY e.transaction_id, a.currency
HAVING SUM(e.amount) <> 0;
```

Without the currency, `+10 USD` and `-10 BTC` would pass.

**3. Idempotency via UNIQUE constraint.** Claim the key first, before the funds
check: `INSERT INTO transactions … ON CONFLICT DO NOTHING`. No row inserted means
the key was used, so return the original result. Two traps:

- Catching the violation and then running a `SELECT` in the same transaction
  fails, because PostgreSQL has already aborted it.
- Checking funds first turns a retry of a transfer that emptied the account into
  "insufficient funds".

All callers share the column, so keys are prefixed: `http:`, `trade:`, `saga:`,
`seed:`. A client key can then never block a trade.

## Balance strategy — write an ADR

Deriving `SUM(entries)` on every read is correct but gets slow. Three options,
and the trade-off is the interesting part:

| Option | Correct | Fast | Note |
| --- | --- | --- | --- |
| Always `SUM(entries)` | ✅ | ❌ | Start here. Correct by construction. |
| Cached `account_balances` row | ⚠️ | ✅ | Can drift; needs the same transaction |
| Periodic snapshot + delta since | ✅ | ✅ | What real ledgers do |

Start with option 1. Move to option 3 once you can *measure* that option 1 is too
slow. "I benchmarked it and then changed it" is a much stronger story than
"I guessed and built the complicated one."

```sql
-- Option 3, added later
CREATE TABLE balance_snapshots (
    account_id     BIGINT         NOT NULL REFERENCES accounts(id),
    last_entry_id  BIGINT         NOT NULL,
    balance        NUMERIC(38,18) NOT NULL,
    created_at     TIMESTAMPTZ    NOT NULL DEFAULT now(),
    PRIMARY KEY (account_id, last_entry_id)
);
```

**Snapshots are only safe per account.** IDs don't follow commit order, so a
snapshot could miss an entry that commits late with a lower ID. The snapshot job
locks the account row, every writer locks it too (or bumps its version), and IDs
are assigned at insert, never in pre-allocated blocks (watch Hibernate's pooled
sequences).

**Target:** p99 on a 1M-entry account ≤ 2× that of a 1,000-entry account.

## Concurrency — the section interviewers push hardest on

Two concurrent withdrawals from the same account must not both succeed against
the same balance. Implement **both** strategies and benchmark them.

**Pessimistic**

```sql
BEGIN;
-- the balance is derived, so the account row is the lock object
SELECT id FROM accounts WHERE id IN ($1, $2) ORDER BY id FOR UPDATE;
-- check sufficient funds
INSERT INTO entries ...;
COMMIT;
```

**Optimistic** — JPA `@Version`, retry on `OptimisticLockException`.

- [ ] Benchmark both with pgbench at 1 / 2 / 4 / 8 / 16 concurrent clients
- [ ] Find and document the crossover point
- [ ] Explain *why* it is where it is (contention rate vs retry cost)

Expected shape: optimistic wins under low contention, loses badly under high
contention because retries multiply. Knowing the shape and having your own
numbers for it is a senior-level answer.

- [ ] Choose and justify an isolation level. Write down why `READ COMMITTED` is
      or is not sufficient here, and what `REPEATABLE READ` would change.
- [ ] Demonstrate write skew in this schema, then show `SERIALIZABLE` prevents it.

## Outbox

Writing to the DB and publishing to Kafka cannot be one atomic operation. The
outbox makes them one *database* transaction, with publication following after.

```sql
CREATE TABLE outbox (
    id           BIGSERIAL PRIMARY KEY,
    aggregate_id TEXT        NOT NULL,
    event_type   TEXT        NOT NULL,
    payload      JSONB       NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at TIMESTAMPTZ
);

-- partial index: only unpublished rows are ever scanned
CREATE INDEX idx_outbox_pending ON outbox (id) WHERE published_at IS NULL;
```

The entries and the outbox row are written in the same transaction. A poller
publishes to Kafka and marks `published_at`. If the app crashes between publish
and mark, the event is re-sent — **at-least-once**, so consumers must be
idempotent. Say this out loud in the interview; it shows you know what guarantee
you actually built.

- Consumers record each event in `processed_events` in the same transaction as
  its effect, and never skip a record on a temporary error.
- With one broker, `acks=all` does not mean "on disk". Topics set
  `flush.messages=1`.
- The poller keeps going while batches are full, or it becomes the bottleneck.

## Saga

A `booking` module (same process, Kafka only): reserve funds into `HOLD` →
confirm booking → capture. If the booking fails or times out, release the hold.

- Saga state is saved *before* each command is sent, so a crash can't strand a hold.
- The ledger records one outcome per command and republishes it when asked again,
  so a lost reply can't strand a hold either.
- After a timeout, the booking is also cancelled, and late replies are ignored.

- [ ] Inject failure at each step
- [ ] Verify clean compensation for every failure point
- [ ] Zero resource leaks across 10k operations

## Test matrix — all must pass

| Test | Proves |
| --- | --- |
| Every transaction sums to zero | Core invariant |
| DB crash mid-transaction | Atomicity |
| Duplicate idempotency key | Exactly-once semantics |
| Concurrent transfers, same account | No lost update |
| App crash mid-outbox-publish | At-least-once delivery |
| Saga failure at step 1 / 2 / 3 | Clean compensation |
| Negative balance attempt | Constraint holds |
| 100k random transfers, then invariant check | Correctness at volume |
| Retry after the account was emptied | Original result, not a 409 |
| Snapshot + delta = full `SUM` while writes run | No missed entry |
| Lost, late and duplicate saga replies | No stranded hold |
| Consumer during a PostgreSQL outage | No skipped event |

Use Testcontainers for a real PostgreSQL. Mocked DB tests prove nothing here.

## Numbers to record

- [ ] Transfers/sec at 1 / 2 / 4 / 8 / 16 threads
- [ ] Optimistic vs pessimistic throughput, with the crossover
- [ ] p50 / p99 transfer latency
- [ ] `EXPLAIN (ANALYZE, BUFFERS)` before and after each index change

---

# Stage B — Matching Engine (Months 9–15)

## The order book

```
   ASKS (sell)              BIDS (buy)
   ───────────              ───────────
   102.5 × 300              100.0 × 500   ← best bid
   102.0 × 150               99.5 × 200
   101.0 × 200  ← best ask   99.0 × 800
```

**Price-time priority**, the rule at nearly every exchange:
1. Better price first
2. At equal price, earlier order first (FIFO)

## Matching algorithm

```
on LimitOrder(side, price, qty):
    book = opposite_side_book(side)

    while qty > 0 and book.best_price crosses price:
        level = book.best_level()
        resting = level.head()                  # FIFO

        fill = min(qty, resting.remaining)
        emit TradeExecuted(resting.id, incoming.id, level.price, fill)

        qty                -= fill
        resting.remaining  -= fill

        if resting.remaining == 0:
            level.pop_head()
            if level.empty(): book.remove_level(level)

    if qty > 0:
        own_side_book(side).insert(price, qty)   # rests in the book
```

"Crosses" means: a buy at price `p` crosses any ask `<= p`; a sell crosses any
bid `>= p`. A market order crosses everything until filled or the book empties.

## Order entry, journal and recovery

- **Validate before the journal.** Unknown owner → `404`; non-positive, off-tick
  or out-of-range price or quantity → `400`. Max price × max quantity ≤ 10⁹ USD,
  so no trade can overflow `NUMERIC(38,18)` and stop settlement forever.
- **IDs are deterministic.** `orderId = inputSequence`,
  `trade_id = (inputSequence, matchIndex)`. Replay gives the same IDs.
- **Release rule.** The journal thread fsyncs in batches and advances
  `durableSequence`. A reply or trade leaves only at or below it.
- **Recovery.** Cut the lost tail, copy the valid records to a new file, fsync,
  rename, fsync the directory, *then* replay. A readable record may exist only in
  the OS cache, so reading it back proves nothing.
- **fsync failed?** Halt and restart. Never retry it.
- **Settings are locked per journal:** tick, lot, limits and fee live in its header.

## Data structures — where the engineering is

| Requirement | Structure | Why |
| --- | --- | --- |
| Best bid/ask in O(1) | Tick-indexed array + cached pointer | Hottest read in the system |
| FIFO within a price level | Intrusive doubly-linked list | O(1) append and unlink |
| Cancel by order ID in O(1) | `Long2ObjectMap<OrderNode>` | See below |
| No allocation on hot path | Preallocated object pool | GC pause destroys p99 |

**The insight worth stating in an interview:** in real markets, the large majority
of orders are cancelled rather than filled. Cancel performance matters more than
match performance. Design for O(1) cancel first.

Tick-indexed array: prices are discrete (tick size), so map price → array index
directly instead of using a tree. Memory for the full range, O(1) access, no
pointer chasing, cache-friendly. The trade-off — memory vs range — is an ADR.

## Latency work

Do these **in order**, measuring after each. Applying all of them at once teaches
nothing because you cannot attribute the improvement.

1. [ ] **Baseline.** Naive `TreeMap` book, HdrHistogram in the harness. Never
       report averages; the tail is the product.
2. [ ] **Baseline with the journal running.** Every later step is compared with
       *this* row, or the comparison isn't fair.
3. [ ] **Kill allocation.** Object pool for order nodes, reuse event objects.
       Verify with JFR that the hot path allocates nothing.
4. [ ] **Data structures.** Tick-indexed array, intrusive list, Agrona
       `Long2ObjectHashMap` (no boxing, better locality).
5. [ ] **Disruptor.** Replace the inbound queue with a ring buffer in front of the
       single-threaded core. Journal and matching consume in parallel.
6. [ ] **Cache-line padding.** `@Contended` on hot fields; check with JOL.
7. [ ] **Profile.** async-profiler flame graph; fix the top item; re-measure.
8. [ ] **GC comparison.** G1 vs ZGC vs Epsilon, with pause distributions.

Record memory use and idle CPU too: the fastest Disruptor wait strategy keeps a
core busy even when idle.

**Targets** — reachable on the JVM for a single-symbol book:

| Metric | Target |
| --- | --- |
| p50 order insert | < 1 µs |
| p99 | < 10 µs |
| p99.9 | < 50 µs |
| Throughput | > 1M orders/sec single-threaded, separate saturation run |

**What the latency covers:** from an order's *scheduled* queue entry to match
complete, at a fixed 100k orders/s. HTTP, fsync and settlement are outside it, so
an HTTP client sees much more. Say so whenever you quote the number.

If p99.9 is much worse than p99, the cause is almost always GC or a cache miss.
Finding out which — and proving it — is the exercise.

## Test matrix

| Test | Proves |
| --- | --- |
| Price-time priority respected | Core correctness |
| Partial fills across multiple levels | Matching loop |
| Cancel a resting order | O(1) unlink, no leak |
| Cancel an already-filled order | Idempotent, no crash |
| Market order against an empty book | Edge case |
| Self-trade (same owner both sides) | Policy decision — document it |
| Replay 1M random orders, verify book state | Correctness at volume |
| Sum of fills equals sum of order quantities | Conservation invariant |
| fsync withheld or failed | Nothing is released |
| Unsynced tail lost, or left with a hole | Recovers, no reused settled trade ID |
| Bad record before a later batch | Corruption: refuses to start |
| Trade queue full | Rejects, then pauses; never drops a trade |

## Numbers to record

- [ ] Latency histogram: p50 / p99 / p99.9 / max, before and after each
      optimization step
- [ ] Throughput (orders/sec), same
- [ ] GC pause distribution during a sustained run
- [ ] Flame graph before and after the top fix

---

# The seam — trade settlement

The matching engine emits `TradeExecuted`. Settlement turns each trade into a
ledger transaction: buyer's cash decreases, seller's cash increases, asset moves
the other way, fee accounts take their cut. All entries, one transaction, sums to
zero.

```
TradeExecuted(buyOrderId, sellOrderId, price, qty)
    │
    ▼
transaction (key = trade:<journalId>:<inputSequence>:<matchIndex>)
    entries:
        buyer.cash    -= price × qty
        seller.cash   += price × qty - fee
        buyer.asset   += qty
        seller.asset  -= qty
        fee_account   += fee
                          ─────────
                          sum = 0, for cash and for asset
```

**Fee:** 0.10% of price × qty, paid by the seller. If it rounds to zero, leave the
entry out (the schema forbids zero amounts).

**Batching:** settlement is what limits the whole system, so one database commit
settles many trades over plain JDBC. Each trade keeps its own key and ledger
transaction. Target: ≥ 5× the rate of one commit per trade, for 5 minutes, with no
growing backlog.

**Backpressure, the answer:** near-full queue → new orders get `429`. If orders
already accepted still fill it → matching pauses. No trade is ever dropped.

**When a trade can't settle normally:**

| Case | What happens |
| --- | --- |
| Account goes negative | Settles anyway, raises an alert |
| Account missing | Dead letter + alert, the rest of the batch settles |
| Same key, different payload | Stop and alert: journal and database disagree |
| PostgreSQL down, lock conflict | Retry the same batch until it commits |


- [ ] `trade_id` is the idempotency key — replayed trades settle exactly once
- [ ] Settlement is asynchronous; the engine never blocks on it
- [ ] Backpressure works as described above. This is a *very* common interview
      question.
- [ ] Failure test: kill settlement mid-batch, restart, verify no double-settle
      and no lost trade
- [ ] Same test again on the Disruptor engine
- [ ] Throughput measured with one commit per trade first, then batched

---

## ADRs to write

One file each in `docs/adr/`. These are the interview script.

1. Why `NUMERIC` and not floating point
2. Derived balance vs cached vs snapshot+delta
3. Optimistic vs pessimistic locking — with the benchmark that decided it
4. Chosen isolation level, and what it does not protect against
5. Outbox over dual-write, and the at-least-once consequence
6. Tick-indexed array vs tree for price levels — memory/range trade-off
7. Single-threaded matching core — why not a thread pool
8. Why the matching engine does not write to the database, and how the journal
   makes that safe
9. Backpressure policy when settlement lags
10. Self-trade policy

---

## Milestones

Every milestone is a valid stopping point with a story to tell.

| Months | Deliverable |
| --- | --- |
| 3–5 | Ledger schema, double-entry, invariant tests green |
| 5–7 | Idempotency, both locking strategies benchmarked, failure tests |
| 7–9 | Outbox + Kafka, saga with compensation |
| 9–11 | Order book: structures, matching, cancel, correctness tests |
| 11–13 | Trade → settlement seam, backpressure, failure tests |
| 13–15 | Latency: histogram, zero-allocation, Disruptor, flame graphs |

Get an offer at month 9? The ledger half alone is already a strong story.

---

## Repository standard

- [ ] `README.md`: problem statement, architecture diagram, key decisions,
      benchmark tables, "what I'd do differently"
- [ ] `docker-compose up` works for a stranger in under 5 minutes
- [ ] `docs/adr/` — the ten decisions above
- [ ] GitHub Actions CI badge; tests run on every push
- [ ] Benchmark results committed as data, not just prose
- [ ] Commit messages in English, written as a narrative of the work

---

## Questions this project answers

**Banking**
- How do you prevent double-spending under concurrent requests?
- What happens if the client retries a payment?
- How do you guarantee the ledger never loses money?
- Why `NUMERIC` and not `double`?
- Which isolation level, and what does it not protect against?
- How do you publish an event and commit a transaction atomically?

**Trading**
- How do you get best bid/ask in O(1)?
- How do you cancel an order in O(1)?
- What is your p99, and what causes the tail?
- How do you avoid allocation on the hot path?
- What is false sharing and where does it show up here?

**Senior, either side**
- Why doesn't the matching engine write to the database?
- What happens when settlement can't keep up?
- The engine crashes after matching but before the journal is on disk. What is lost?
- Is a journal record you can read after a crash really on disk?
- Where would this break at 10× the load?
