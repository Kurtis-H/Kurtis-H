# When the fakes disagree with the API

**Projects:** [api-performance-lab](https://github.com/Kurtis-H/api-performance-lab) (the booking API), [booking-web](https://github.com/Kurtis-H/booking-web) (React) and [booking-mobile](https://github.com/Kurtis-H/booking-mobile) (Flutter).

## The risk

Both apps run most of their tests against a fake backend, which is fast, deterministic and works offline. Pact contracts already kept the shapes of requests and responses honest. But a contract checks shapes, not arithmetic. If a fake prices a promo code differently from the API, a test can assert a total that the real checkout would never show, and it still passes.

## What I did

I wrote the pricing rules once, as data: [13 cases](https://github.com/Kurtis-H/api-performance-lab/blob/main/contracts/pricing-cases.json) on the API's seeded promo codes. They cover:

- a percentage rounding down to the cent;
- upper and lower case codes;
- a code that applies only to seats, or only to products;
- the minimum order exactly at the limit and one cent under it;
- a fixed amount larger than what it applies to;
- expired and unknown codes.

Three suites run the same cases:

- The **API** runs them against its real pricing code.
- **booking-web** runs them against its fake API (TypeScript).
- **booking-mobile** runs them against its fake backend (Dart).

Each app keeps a copy of the cases file, and its CI diffs that copy against the API's file on main. If the rules change, the apps' builds fail until their copies and their fakes catch up.

## What it found

The first run failed in both fakes:

- **Web, 2 of 13:** the fake had no `SEATS20` code at all.
- **Mobile, 6 of 13:**
  - it compared the $20 minimum against products only, not the whole order;
  - it ignored what a code applies to;
  - a $5-off-products code could take $5 off a $3 product.

None of these broke a test before. The fakes' own tests had been written to match the fakes.

## What I took from it

A fake is a second implementation of the rules, so it needs the same tests as the first. Shared, data-driven cases are a cheap way to give both the same tests, and checking for drift in CI keeps them shared.
