# A chaos test that passed for the wrong reason

**Project:** [order-events](https://github.com/Kurtis-H/order-events), a Spring Boot and Kafka order flow with a transactional outbox and a consumer that counts seats sold per show.

## The claim to test

The outbox promises that no order's event is lost or doubled when Kafka or Postgres fails. Crash tests had proven that for single, precise failures. The open question was whether it held **under load, with infrastructure failing mid-stream**.

## The setup

[Toxiproxy](https://github.com/Shopify/toxiproxy) sits between the service and both Kafka and Postgres in CI. One detail matters: Kafka hands clients the address of the broker to connect to, so it is configured to advertise the proxy's address. Otherwise only the first connection would go through the proxy, and the cuts would miss the real traffic.

A k6 script places orders at 20 a second while a second scenario drives the proxy:

- adds 500 ms of latency to Kafka, then cuts it for 8 s;
- cuts Postgres for 5 s.

Afterwards a script reads the database directly, since only Postgres knows which orders really committed. It requires:

- every committed order sold exactly once;
- nothing dead-lettered (an outage isn't a poison message);
- every order k6 was told was accepted actually saved.

## The first run passed, and that was the problem

1,172 of 1,200 orders were accepted, the 28 sent during the Postgres cut failed with an error, and every committed seat was sold exactly once.

I expected a failure. The consumer retries a failed database write only three times, 200 ms apart, before dead-lettering it, and a 5-second outage is far longer than that. So I asked why the consumer never met the outage.

The answer: **while Postgres is down, no order can commit, so no new event exists, and the relay can't read the outbox either.** Nothing reached the consumer during the cut. The test was cutting a dependency at a moment when nothing depended on it.

## Making the failure land

The cuts were retimed so that Postgres goes down *just as a Kafka backlog starts arriving at the consumer*: cut Kafka, let the outbox fill, restore Kafka, and half a second later cut Postgres. The final run:

- 100 s of orders at 20 a second;
- Kafka slowed, then cut;
- Postgres cut for 5 s while the first backlog drains;
- a second backlog, then Postgres cut for **45 s**, longer than the connection pool's 30 s wait;
- one more cut at steady state.

**Result: no bug.** 1,461 orders accepted, 2,922 seats committed, 2,922 sold, nothing unsent and nothing dead-lettered.

## Why it holds, and where it stops

My expectation had missed the connection pool. Each retry waits up to 30 s for a database connection before it fails, so the three retries span about two minutes. That outlasts a 45-second outage. An outage longer than about two minutes would send events to the dead-letter topic, and they'd need replaying. The README says so, instead of claiming the system survives any outage.

## What I took from it

- **A passing chaos test proves nothing until you know the failure reached the code under test.** Ask what was in flight at the moment of the cut.
- **Write down your prediction before the run.** My wrong prediction is what made me look at why it passed.
- **Report the limit along with the pass.** "Survives a 45 s Postgres outage under load, not one past about two minutes" is more useful than "resilient".
