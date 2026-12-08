# Proving an outbox survives a crash

**Project:** [order-events](https://github.com/Kurtis-H/order-events), a Spring Boot and Kafka order flow, with a consumer that keeps seats sold per show.

## The problem

Placing an order saved it to Postgres and published `OrderPlaced` to Kafka, waiting for Kafka's acknowledgement inside the database transaction. That is a dual write, and it has two problems:

- **Kafka down:** every order failed. An earlier deep scan had already found that waiting on a down broker used up the database connections.
- **A crash between the two writes:** an event could exist for an order that never committed, or an order could commit with no event.

## The change

A [transactional outbox](https://github.com/Kurtis-H/order-events/pull/8). The event is written to an `outbox` table in the order's own transaction. A relay then publishes waiting rows in order, waits for each acknowledgement, and marks the batch sent, all in one transaction. A crash anywhere leaves the batch to be sent again, so an event can arrive twice but is never lost. The consumer already drops repeats by message id.

## Proving it

Saying "the outbox makes it safe" is easy. The proof is to crash the process at the exact moments that matter. In `OutboxCrashTest` the relay doesn't run on a timer; the test runs each pass by hand:

| Crash | What must happen |
|---|---|
| After the order commits, before anything is sent | The event waits in the outbox and goes out on the first pass after restart |
| After Kafka took the events, before they were marked sent | They're sent again with the same message ids, and seats sold still counts each order once |

The tests run against a real Kafka and a real Postgres, in Testcontainers.

**Planted bugs** prove that the tests can fail:

- `dual-write` goes back to sending after the commit with nothing kept to retry. It fails exactly the four crash tests and the broker-down test, and nothing else.
- The existing `no-dedupe` bug now also fails the resend test. That test only passes because the consumer is idempotent, and the bug run shows it.

**The broker-down test was rewritten to match.** It used to require a fast 503. Now orders are taken (201) while Kafka is unreachable, every event waits in the outbox, and reads keep answering.

## Under load

A k6 test in CI places 1,500 orders from 25 virtual users while sampling `GET /orders/outbox`. At the end it requires seats sold to equal seats ordered exactly.

**The first run failed.** The orders themselves were fast (p95 57 ms), and every event arrived exactly once. But the outbox fell 1,481 events and 9 seconds behind, because the relay waited for each acknowledgement before sending the next event: one round trip per event.

**The fix:** the relay now hands the whole batch to the producer and then waits for all the acknowledgements. The idempotent producer keeps each partition's order, and the batch is still marked only after every acknowledgement arrives.

**The rerun:** the oldest event never waited more than a second, the backlog peaked at 540 instead of 1,481, and 3,000 of 3,000 seats were counted, each once. The crash tests and the planted-bug proof passed unchanged.

## What I took from it

- **A pattern is only as good as the test that crashes it at the right moment.** Running the relay by hand made those moments exact and repeatable.
- **Correct isn't the same as able to keep up.** The crash tests proved the outbox was correct. Only load showed it couldn't keep up with a burst.
