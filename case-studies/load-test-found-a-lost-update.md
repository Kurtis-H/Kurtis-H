# A load test found a lost update the API tests had passed

**Project:** [venue-service](https://github.com/Kurtis-H/venue-service), a Spring Boot API with optimistic locking (an `ETag` per venue, and `If-Match` required to change it).

## The setup

venue-service already had an API test for concurrent edits. Eight threads send an edit from the same version at once, and exactly one may win while the rest get `412 Precondition Failed`. It passed in every run.

I added a [k6 load test](https://github.com/Kurtis-H/venue-service/blob/main/perf/venues.js) with three scenarios: browsing, ordinary edits, and contention. In the contention scenario, each iteration reads one venue's `ETag` and sends ten edits with it in parallel. Two checks run on every batch: only 200 or 412 may come back, and at most one edit may win.

## What it found

The latency budgets passed easily (p95 around 20 ms), and no request returned a 500. But **70% of the contention batches had more than one winner** (5,739 of 8,205).

The difference from the API test was the values sent. The API test's editors each sent a new capacity. The load test sent the same ten values over and over, so some edits set the capacity the venue already had. Such an edit passed the version check in Java. JPA then saw nothing to change, so it wrote nothing: no `UPDATE`, no version increment, nothing for the real edit to collide with. Both clients got 200. The no-op's client was told the capacity was X just as someone else changed it to Y.

## How I fixed it, and how I proved it

I followed the same rule as everywhere in the portfolio: write a test that fails on the bug, then fix it.

1. Two new API tests went in on their own commit, and [CI failed on them](https://github.com/Kurtis-H/venue-service/pull/8):
   - a deterministic one: an edit that keeps the same capacity must still change the `ETag`;
   - a concurrent one with half the editors sending the current capacity. CI's first round gave four winners: `[200, 200, 200, 412, 200, 412, 412, 412]`.
2. The fix replaced "check in Java, let JPA write" with a single conditional `UPDATE ... SET capacity = ?, version = version + 1 WHERE id = ? AND version = ?`. Zero rows changed means the client was stale, and gets a 412. The version moves on even when nothing else changes, so two edits from one version can never both succeed.
3. The planted `lost-update` bug (the version check switched off) now also fails both new tests, so the bug gate covers them too.
4. Rerunning the load test: **0 batches with two winners**, out of 11,390. Latency was unchanged: browse p95 18 ms, edit p95 22 ms, and about 131,000 requests in 40 seconds with none failed.

## What I took from it

- **A passing concurrency test only proves the inputs it tried.** Load tests repeat values, retry and overlap in ways a handwritten test doesn't, so in a load test, correctness checks earn their place next to the latency budgets.
- **ORM version checks only fire when the ORM writes.** Anything that skips the write, such as a no-op, a dirty-checking shortcut or a bulk update, skips the lock as well.
