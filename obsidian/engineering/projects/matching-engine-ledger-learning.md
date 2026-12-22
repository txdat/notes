# Matching Engine + Ledger — What to Learn

> What I should *understand* by the end of [[matching-engine-ledger]], and how I
> prove it. [[matching-engine-ledger-plan]] says **when** to learn each topic.
> Part of [[banking-trading backend engineer]].

---

## How to use this note

- Learn a topic in the sprint that needs it, not before.
- **Break it** is the real lesson: cause the failure on purpose, watch it, then
  fix it. Reading alone doesn't count.
- Tick a topic only when I can do all three without notes:
  1. explain it in English in 2 minutes
  2. point at the test or number in this repo that shows it
  3. say what it does **not** protect against
- Details go in the linked topic note. This note stays an index.

| Priority | Meaning |
| --- | --- |
| 🔴 Core | Interviewers push on it, and the project fails without it |
| 🟡 Useful | Know it well enough to defend my choice |
| ⚪ Light | Know what it is and why I used it or didn't |

---

## The five big lessons

If I remember only five things from this project:

1. **Correctness is about what happens between two steps.** Between publish and
   mark, match and fsync, commit and reply. Always ask: "what if it crashes
   *here*?"
2. **"Exactly once" is at-least-once plus a unique key.** Delivery repeats; the
   effect doesn't.
3. **Decide what may be seen before it is safe.** The engine can run ahead of the
   disk because nothing outside can observe it.
4. **The slowest durable step sets the system's speed.** A 1M orders/s engine
   doesn't help if settlement manages far less.
5. **Measure, change one thing, measure again.** Otherwise I can't say what helped.

---

## 1. Money and double-entry · 🔴 · A1–A3

- [ ] **Decimal money.** Binary floating point can't store 0.1 exactly. In
      `BigDecimal`, `2.0` and `2.00` are not `equals`.
- [ ] **Double-entry.** Money moves, it is never created. Entries sum to zero *per
      currency*, and balances are derived.
- [ ] **Property-based testing.** State a rule and let jqwik search for a case that
      breaks it.

**Break it:** use `double` for 1M small transfers and look at the total.
**Be ready for:** Where does the first money come from, if everything sums to zero?

## 2. Transactions and concurrency in PostgreSQL · 🔴 · A2–A9

Notes: [[mvcc]] · [[isolation-levels]] · [[wal-and-recovery]] · [[spring]]

- [ ] **MVCC.** Readers don't block writers, so "read, check, write" can act on an
      old balance.
- [ ] **Row locks and lock order.** `FOR UPDATE` on the account row; always lock in
      ascending ID order to avoid deadlocks.
- [ ] **Optimistic locking.** Cheap when conflicts are rare. Under contention,
      retries multiply.
- [ ] **Isolation levels.** `REPEATABLE READ` still allows write skew.
      `SERIALIZABLE` rejects it, and the caller must retry.
- [ ] **An error aborts the whole transaction.** Why `ON CONFLICT DO NOTHING` beats
      catching a unique violation.
- [ ] **IDs don't follow commit order.** Why a snapshot "up to ID n" can miss an
      entry.
- [ ] **`@Transactional` is a proxy.** A call within the same class bypasses it.

**Break it:** remove the lock and let 50 threads overdraw one account. Then run
A→B and B→A together without a lock order and get a deadlock.
**Be ready for:** Which isolation level did I choose, and what can still go wrong?

## 3. Idempotency, outbox and saga · 🔴 · A4, A11–A13

Notes: [[idempotency]] · [[outbox]] · [[saga]] · [[kafka]]

- [ ] **Idempotency keys.** The unique constraint decides, not a check in code. Same
      key with a different payload is an error.
- [ ] **Dual write.** A database commit and a Kafka publish can't be one atomic step.
      The outbox makes the *intent* part of the commit.
- [ ] **At-least-once consumers.** Record the event ID in the same transaction as the
      effect. Commit the offset last.
- [ ] **What `acks=all` really promises.** Replicas have it, not that a disk has it.
      With one broker that matters.
- [ ] **Saga.** Save the state before sending the command. Every step needs an answer
      for: failed, timed out, answered twice, answered late.

**Break it:** kill the app between publish and mark. Then drop a saga reply and
watch the hold get stranded without the republish rule.
**Be ready for:** What guarantee did I build, in one honest sentence?

## 4. PostgreSQL performance · 🟡 · A7, A10, A14, B5

Notes: [[indexes-and-explain]] · [[query-optimization]] · [[partitioning]] · [[autovacuum]]

- [ ] **`EXPLAIN (ANALYZE, BUFFERS)`.** Read it from the inside out: rows, loops,
      buffers.
- [ ] **Snapshot plus delta.** Bound the work per read without storing a balance that
      can drift.
- [ ] **Commit cost.** Each commit waits for the WAL to reach disk, so many trades
      per commit is the biggest lever.
- [ ] **Partitioning.** Helps only queries that filter on the partition key. Balance
      queries here don't.

**Break it:** settle one trade per commit and find the ceiling. Then batch.
**Be ready for:** Why is batching safe if the batch crashes halfway?

## 5. Durability and crash recovery · 🔴 · B4–B5

Notes: [[wal-and-recovery]]

The least common topic among backend candidates, so worth going deep.

- [ ] **`write` is not `fsync`.** Written data sits in the OS cache. A process crash
      keeps it; a power loss doesn't.
- [ ] **A failed `fsync` can't be retried.** The OS may drop the data and report
      success next time.
- [ ] **Torn and out-of-order writes.** Checksums find bad records; batch markers tell
      a lost tail from corruption.
- [ ] **Atomic file replace.** New file → `fsync` → rename → `fsync` the directory.
- [ ] **Deterministic replay.** Same inputs, same order, same IDs. No clock, no random,
      no hash-order loops in the core.

**Break it:** release trades before `fsync`, cut the journal tail, restart, and
find a trade whose order no longer exists.
**Be ready for:** How is my journal like a database WAL, and how is it different?

## 6. Order books and matching · 🔴 for trading · B1–B2

- [ ] **Price-time priority** and partial fills across levels.
- [ ] **Data structures follow the workload.** Most orders are cancelled, so O(1)
      cancel comes first.
- [ ] **Tick array vs tree.** Memory and a fixed price range, traded for speed.
- [ ] **Oracle testing.** Keep the slow, simple version forever and compare against it.

**Break it:** put a bug in the optimized book and check that the oracle finds it.
**Be ready for:** What happens to a market order when the book is empty?

## 7. Low-latency Java · 🔴 for trading, 🟡 for banking · B6–B10

Notes: [[java-memory-model]] · [[jvm-internals]] · [[jit-compilation]]

- [ ] **Java Memory Model.** How `durableSequence` safely passes from the journal
      thread to settlement: volatile, release/acquire, happens-before.
- [ ] **Single-writer principle.** One thread owns the state, so there is nothing to
      lock.
- [ ] **Allocation and GC.** The best GC tuning for a hot path is no garbage.
- [ ] **Caches.** Arrays beat pointers. False sharing: two threads slow each other
      down through one cache line.
- [ ] **Ring buffer and wait strategies.** Busy-spin is fastest and burns a core.
- [ ] **JIT.** Warm-up, inlining, and why a first run means nothing.

**Break it:** remove the `@Contended` padding and measure. If nothing changes, say
so: that is a result too.
**Be ready for:** What causes my p99.9, and how do I know?

## 8. Measuring honestly · 🔴 · A7, B3, B10

- [ ] **Percentiles, not averages.**
- [ ] **Coordinated omission.** Measure from when an order *should* have been sent, or
      a stall hides itself.
- [ ] **Latency and throughput are separate runs.**
- [ ] **Fair baselines.** Same machine, same load, one change at a time.
- [ ] **State the boundary.** My p99 excludes HTTP, `fsync` and settlement. Always
      say so.

**Break it:** measure from the *actual* send time, add a 50 ms pause, and compare
the two histograms.
**Be ready for:** What would an HTTP client really see?

## 9. Overload · 🔴 · B4–B5

- [ ] **Every queue is bounded.** An unbounded queue only delays the failure.
- [ ] **Block, drop or reject.** Reject at the edge, pause as a last resort, never drop
      a trade.
- [ ] **Follow the pressure.** PostgreSQL slows → queue fills → `429` to the client.

**Break it:** stop PostgreSQL during a load test and watch each stage react.
**Be ready for:** Where does it break at 10× the load?

## 10. Architecture and engineering habits · 🟡 · all sprints

Notes: [[hexagon]]

- [ ] **Hexagonal, where it pays.** For the ledger's rules, not for the engine's hot
      path.
- [ ] **Ports as whole operations.** "Post this transfer", not `save()`.
- [ ] **Boundaries the build enforces.** ArchUnit fails, so nobody has to remember.
- [ ] **Decision records.** Options, choice, reason, and what I gave up.
- [ ] **Failure tests.** Testcontainers and Toxiproxy instead of mocks.
- [ ] **Saying no.** Each out-of-scope item has a reason I can defend.

**Be ready for:** What would I do differently if I started again?

---

## Only lightly · ⚪

| Topic | Enough to know |
| --- | --- |
| Virtual threads ([[virtual-threads]]) | Good for requests that wait, no help for the matching core |
| Event sourcing, CQRS ([[cqrs]]) | The journal and the ledger entries already use the core idea |
| Consensus, replication | What a second instance would need, and why it's out of scope |
| Kernel bypass, FPGA | Why real exchanges go below my numbers |
| FIX / ITCH | What they are for |

---

## Evidence log

One line per topic when I tick it. This becomes my interview prep.

| Topic | Test, number or ADR | What surprised me |
| --- | --- | --- |
| | | |
