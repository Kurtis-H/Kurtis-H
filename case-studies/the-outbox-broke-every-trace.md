# The outbox broke every trace

**Project:** [order-events](https://github.com/Kurtis-H/order-events), a Spring Boot and Kafka order flow with a transactional outbox (see [Proving an outbox survives a crash](proving-an-outbox-survives-a-crash.md)).

## The problem

Distributed tracing exists to answer one question: what happened to *this* request? For an order that means following it from `POST /orders`, through the Kafka send, to the consumer that counts the seats. Spring Boot and Spring Kafka do most of this automatically: turn on observation and the `traceparent` header carries the trace from the producer to the consumer.

But this service doesn't send to Kafka during the request. The outbox writes the event to a table, and a relay sends it later, on its own thread, after the request has finished. I suspected the automatic propagation would not survive that gap, so I wrote the test before writing any fix.

## The test

`TracingTest` exports spans to an in-memory exporter, places one order, and waits for the consumer. Then it requires:

- the Kafka send and the consumer to be in **the same trace as the HTTP request**;
- the consumer's parent span to be **the send**, so the chain is unbroken.

## What it showed

It failed as I'd guessed. The request's trace held only the server span. The send and the consumer were there, correctly linked to each other, but in a separate trace that started on the relay thread. Every event began its own trace, so no order could be followed from the request to the consumer. That's exactly the question tracing is meant to answer.

Nothing was wrong in any single component. Each library did its job. The outbox, which is the reason the service is reliable, is what cut the thread of context.

## The fix

The trace travels with the event, the same way the payload does:

- A migration adds a `traceparent` column to the outbox.
- When an order writes its outbox row, it also saves the current trace context as a W3C `traceparent`.
- The relay resumes that context for each row and sends inside it. From there, Kafka observation carries it to the consumer as usual.

The test then passed: request, outbox publish, Kafka send and consumer in one trace.

## A second finding from the planted bugs

order-events has planted bugs, and CI proves each one is caught by the tests meant to catch it, and *only* those. With the `contract-drift` bug on, the consumer can't read the message and dead-letters it, and `TracingTest` failed too, which the proof flags as wrong.

The tracing was right: a dead-lettered message's trip to `orders.DLT` shows up in the same trace, which is useful when debugging. The test was too strict: it expected exactly one producer and one consumer span. It now picks the `orders` send and receive by name, and the planted-bug proof is clean again.

## What I took from it

- **Automatic instrumentation stops at thread and storage boundaries.** Anything that saves work for later (an outbox, a queue table, a scheduled job) has to carry the context itself.
- **Write the trace test before the fix.** "Tracing is on" and "one request is one trace" are different claims, and only a test can tell them apart.
- **The planted-bug proof also checks that a test fails for the right reason.** It caught a test that would have failed on unrelated breakage.
