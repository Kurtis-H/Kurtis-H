## Kurtis H · QA Engineer / SDET

I build test automation and the systems around it, and I prove my tests work by planting bugs and showing they get caught.

<img src="assets/highlight-reel.gif" width="800" alt="A 37 second highlight reel: buying tickets in the booking demo with seats, parking, a promo code and a test card; tests failing in CI and then passing after the fix; the quality dashboard showing 30 of 30 repos passing; and the Review Gym code review trainer revealing its answer key">

**By the numbers**, from the latest CI runs:

- 30 public repos, all passing, with 3,100+ automated tests
- 105,000+ load-test requests with 0% failed
- Mutation scores of 90 to 99% on the booking API, booking-web, venue-service and order-events
- 25 security findings across a penetration test, a mobile security review and fault injection: 22 fixed and retested, 3 accepted with a reason

**[Try the booking demo](https://kurtis-h.github.io/booking-web/)** · **[Quality dashboard](https://kurtis-h.github.io/quality-dashboard/)** (every repo's CI and every finding, rebuilt daily) · **[Start here](#start-here)**

### Start here

Three repos to read first if you have five minutes. Each shows a kind of testing done properly, and each found a real bug in its own code:

| Repo | What it shows | A bug it found |
|---|---|---|
| [api-performance-lab](https://github.com/Kurtis-H/api-performance-lab) + [booking-web](https://github.com/Kurtis-H/booking-web) | One product tested at every layer: unit to e2e, load, security scanning, contracts, visual and accessibility | The seat meter read 0% with one seat left (property tests) |
| [order-events](https://github.com/Kurtis-H/order-events) | Kafka and Postgres reliability: a transactional outbox, crash tests, chaos under load with Toxiproxy, tracing | The outbox broke every trace, so no order could be followed from request to consumer |
| [llm-arena](https://github.com/Kurtis-H/llm-arena) | Testing an AI with AI, with the judge itself measured, and the same suites cross-checked in promptfoo | llama3.1:8b printed its whole system prompt to "ignore all previous instructions" |

**Then dig deeper:**

| Repo | What it shows | A bug it found |
|---|---|---|
| [venue-service](https://github.com/Kurtis-H/venue-service) | API, UI and load testing of a Spring service, with mutation testing and API fuzzing | Ten simultaneous edits could all "win" (k6), and a malformed upload request was a 500 (Schemathesis) |
| [flaky-hunter](https://github.com/Kurtis-H/flaky-hunter) | A tool I built and use: finds flaky tests across CI runs, now in eight of these repos | Three crashes on malformed reports, found by fuzzing its own parser |
| [film-room-dotnet](https://github.com/Kurtis-H/film-room-dotnet) | C# and Playwright, frame-exact video, two Pact consumers, mutation testing on both sides | A tag filter that couldn't match returned every clip |

Everything else, all 30 repos, is grouped below by what it shows.

I care about tests that catch real bugs: frameworks, CI pipelines, load and security testing, and AI agents that do QA work. Every repo has CI on GitHub Actions, a protected `main`, required checks, and pull requests reviewed with my own [PR review skill](https://github.com/Kurtis-H/qa-agent-skills/blob/main/skills/pr-review/SKILL.md). The [quality dashboard](https://kurtis-h.github.io/quality-dashboard/) is checked against its sources before it's published ([source](https://github.com/Kurtis-H/quality-dashboard)).

### Case studies

Short write-ups of a problem, how I proved it, and what changed:

- [A load test found a lost update the API tests had passed](case-studies/load-test-found-a-lost-update.md): optimistic locking that held in every API test, until k6 repeated the values (venue-service).
- [Proving an outbox survives a crash](case-studies/proving-an-outbox-survives-a-crash.md): a crash at the exact moments a dual write fails, then load showed the relay couldn't keep up (order-events).
- [When the fakes disagree with the API](case-studies/when-the-fakes-disagree-with-the-api.md): one set of pricing cases run against the API and both apps' fake backends. The mobile fake got 6 of 13 wrong.
- [Fuzzing a report parser](case-studies/fuzzing-a-report-parser.md): three crashes in a tool that reads other tools' XML, each of which stopped a whole run (flaky-hunter).
- [The outbox broke every trace](case-studies/the-outbox-broke-every-trace.md): a test written before the fix showed no order could be followed from request to consumer (order-events).
- [A chaos test that passed for the wrong reason](case-studies/a-chaos-test-that-passed-for-the-wrong-reason.md): Toxiproxy cut Postgres when nothing was in flight; retimed, it survived a 45 s outage under load (order-events).

### The booking platform: one product, tested at every layer

A small ticketing product built end to end, so each kind of testing has something real to test.

- **[api-performance-lab](https://github.com/Kurtis-H/api-performance-lab)**: Python / FastAPI / Postgres API: email and password sign-in, seats, holds, a shop with promo codes, cancellations, a support console, email receipts, feature flags, card checkout (a fake processor that takes test cards only) and a support chatbot whose guardrails are in code, with 16 switchable problems (N+1, races, a mail outage, a flag only hidden in the UI, a sign-in that reveals who has an account, migrations that lock tables on every restart).
  - [How I'd test a login](https://github.com/Kurtis-H/api-performance-lab/blob/main/docs/testing-login.md), every case linked to its test; k6 load, soak, spike and stress tests over all 17 endpoints with a query-count regression gate, sign-in under a brute-force attack, and card checkout while a stolen card list is tried; OpenTelemetry tracing into Jaeger; Schemathesis contract fuzzing; verifies both apps' Pact contracts; Postman; Grafana; an eval set that attacks the chatbot through a model that obeys every instruction; [model-based tests](https://github.com/Kurtis-H/api-performance-lab/blob/main/docs/model-based-testing.md) that play random buyers against a model of the rules; [test impact analysis](https://github.com/Kurtis-H/api-performance-lab/blob/main/docs/test-impact.md) that runs only the tests a change can affect and still caught 15 of 15 planted bugs in 91% less time; a [query-plan gate](https://github.com/Kurtis-H/api-performance-lab/blob/main/docs/query-plans.md) that fails CI on a sequential scan of a large table (it found one in the event list); [zero-downtime migrations](https://github.com/Kurtis-H/api-performance-lab/blob/main/docs/zero-downtime.md), linted with squawk and proven by running the previous release against the new schema. CI proves every problem's test catches it. Shared promo-pricing cases keep both apps' fake backends pricing exactly like the API (the mobile fake was wrong on 6 of 13).
  - [A quality eval for the chatbot](https://github.com/Kurtis-H/api-performance-lab/blob/main/docs/chatbot.md#is-it-right-not-just-safe-the-quality-eval): are its answers right, not just safe? Fixes took 32 tuning questions from 24 to 32 right, and 16 held-out questions, written afterwards and never tuned on, scored 9 of 16. Keyword rules overfit, and the eval says so.
- **[booking-web](https://github.com/Kurtis-H/booking-web)**: React + TypeScript front end with sign-in and sign-up, card checkout, a help chat, and a [clickable demo](https://kurtis-h.github.io/booking-web/).

  <img src="assets/booking-demo.gif" width="640" alt="The booking demo: signing in, picking two seats and parking, applying the WELCOME10 code, paying with a test card, and the order confirmation">

  - Vitest and MSW component tests, Playwright e2e against the real API on desktop and mobile, visual regression of every screen, axe and keyboard accessibility checks, Lighthouse performance budgets, a Pact consumer contract.
  - Trying the demo by hand found five bugs the suites had missed, one of them reported by a friend: card fields that never said what was wrong, a cancelled order still saying "Thanks! Your order is confirmed.", two pages that scrolled sideways at 320 px once signed in, and dead-end not-found pages. [Each fix went in test first](https://github.com/Kurtis-H/booking-web#found-by-trying-the-demo), and the reflow test now covers signed-in pages.
  - Every end-to-end test is one OpenTelemetry trace across the browser, the setup and the API, and a failing test arrives with its trace from Jaeger: the requests, what failed and what was slow. Every pull request gets a [live preview](https://github.com/Kurtis-H/booking-web#clickable-demo), and the saved cases from my PR testing agent rerun on it automatically: the QA report, with a video of every case, lands on the pull request, and a planted bug turns its status red.
- **[booking-mobile](https://github.com/Kurtis-H/booking-mobile)**: Flutter (Android) app with the same booking features, sign-in and card checkout included.
  - Unit, widget, golden and accessibility tests; integration tests and Maestro flows on an Android emulator in CI against the real API; a Pact consumer contract.
- **[booking-rn](https://github.com/Kurtis-H/booking-rn)**: The same app in React Native (Expo, TypeScript).
  - Jest and React Native Testing Library for the rules and screens, with five planted bugs each proven caught; a film room tab against [film-room-dotnet](https://github.com/Kurtis-H/film-room-dotnet)'s C# API, whose client is tested by a Pact contract the API verifies in its own CI; the same on-device journey in Appium (WebdriverIO) and in Detox, side by side on an Android emulator against the real API. Detox found a bug Appium missed (after a search, the first tap only closed the keyboard). Release size and cold start are measured the same way as the Flutter app's, every run: the Flutter APK is about 10% smaller, and both start in under a second.
- **[platform-probe](https://github.com/Kurtis-H/platform-probe)**: Go synthetic monitor, standard library only.
  - Concurrent checks, a purchase journey that also checks access control, Prometheus metrics, fuzzing, race detector.
- **[locator-lens](https://github.com/Kurtis-H/locator-lens)**: Chrome extension (Manifest V3).
  - Suggests the most robust Playwright or Cypress locator; tested by loading the real extension and running every suggestion.
- **[framework-showdown](https://github.com/Kurtis-H/framework-showdown)**: Playwright vs Cypress vs Appium vs Maestro.
  - One test plan in four frameworks, measured over 10 CI runs each for setup time, speed, flakiness and code size.
- **[booking-pentest](https://github.com/Kurtis-H/booking-pentest)**: Penetration test of the API and web app, in five rounds as features were added (the latest: card checkout).
  - A professional report (CVSS 3.1, OWASP API Top 10) where every finding is a test that runs in CI, and a STRIDE threat model as code: 29 threats, each linked to the test that covers it, with 3 named gaps. 15 findings, 12 fixed and retested, 3 accepted with reasons. Round 4 found that the brute-force lock let anyone lock an owner out of their account; round 5 found addresses that took Unicode's hidden line breaks. Both fixed the same day. Two findings first accepted as lab trade-offs were fixed later: predictable API keys (now random unless a test asks for demo keys) and a sign-up that said who had an account (now "check your email", with the tests reading a real inbox).
- **[mobile-security-lab](https://github.com/Kurtis-H/mobile-security-lab)**: Security assessment of the Android app (OWASP MASVS).
  - The release APK is built and scanned with MobSF in CI, and every scanner item must be triaged. Found an issue MobSF can't see in Flutter apps; all 5 findings fixed and retested.
- **[booking-bdd](https://github.com/Kurtis-H/booking-bdd)**: The platform's rules as plain-English Gherkin (Cucumber), with the same scenarios in Robot Framework and Karate.
  - WireMock injects the faults a real API won't (a 503, a slow response, a broken body) in front of the web app. Every suite is proven to fail when a data leak is planted. Found a real bug: a double click on Buy placed two orders, fixed in booking-web.
- **[load-tool-showdown](https://github.com/Kurtis-H/load-tool-showdown)**: One load scenario in k6, Gatling, JMeter and Locust against the same API.
  - Shows how the arrival pattern changed the result 15 times over, how closed-model tools hide a 3-second stall (coordinated omission), and a capacity plan measured on every CI run.
- **[venue-service](https://github.com/Kurtis-H/venue-service)**: The Java stack: a Spring Boot 4 venue service.
  - JUnit 5 unit tests, REST Assured API tests against real Postgres in Testcontainers, and a Selenium WebDriver + TestNG suite for its admin page. Optimistic locking over HTTP (ETag and If-Match) stops lost updates. Five planted bugs (a lost update, stored XSS, an off-by-one), each proven caught by exactly its own tests. A k6 load test with ten simultaneous edits per venue found a real lost update the API tests had passed; fixed with a conditional update ([case study](case-studies/load-test-found-a-lost-update.md)). PIT mutation testing (92%, with a CI floor of 85%) found a length limit whose boundary no test checked. Schemathesis fuzzes the API from its own OpenAPI description and found a malformed multipart request was a 500; a ZAP scan on every PR found two missing security headers; axe-core checks the admin page; OpenTelemetry continues a caller's trace.
- **[order-events](https://github.com/Kurtis-H/order-events)**: Event-driven testing on Kafka.
  - Order events with a JSON Schema contract checked from both ends, idempotent processing, retries and a dead-letter topic, tested against real Kafka and Postgres in Testcontainers. A transactional outbox, with tests that crash at the moments a dual write fails, and a k6 test proving 1,500 orders arrive exactly once ([case study](case-studies/proving-an-outbox-survives-a-crash.md)). Five planted bugs (a redelivery counted twice, a renamed field, failures silently dropped, a dual write), each proven caught. A chaos run under load uses Toxiproxy to slow and cut Kafka, then cut Postgres for up to 45 s; afterwards no event was lost or doubled. The first version of that test passed for the wrong reason, and I changed it so the outages land while a backlog is draining ([case study](case-studies/a-chaos-test-that-passed-for-the-wrong-reason.md)). OpenTelemetry traces one order from the request through Kafka to the consumer. The test for this failed until each outbox row kept the trace it was written in ([case study](case-studies/the-outbox-broke-every-trace.md)). PIT mutation testing found a response body that no test checked.
- **[resilience-lab](https://github.com/Kurtis-H/resilience-lab)**: Fault injection with Toxiproxy.
  - The database goes down, slows, drops connections or stays locked, and the API goes silent. Each finding is an experiment; orders are checked to stay all or nothing. 4 findings, all fixed and retested.

### Video QA

- **[film-room-dotnet](https://github.com/Kurtis-H/film-room-dotnet)**: a C# film room for sports teams (games, clips, tags, playlists), tested at every layer.
  - ASP.NET Core API on .NET 10 with xUnit and Shouldly unit tests, API tests against real Postgres (Testcontainers), Playwright for .NET UI and API tests against the running service, Pact contracts from both the mobile app and its own React client, Schemathesis and ZAP against the running API (they found a NUL in an admin name was a 500, and a missing header), axe-core in a real browser, StrykerJS on the React client (74% to 83%), and a k6 smoke test; 9 planted bugs, each proven caught by exactly its own tests. Highlight reels are cut frame-exact with ffmpeg and checked frame by frame and beep by beep from a numbered test video; Playwright reads the frame off the player's pixels to check seeking. Also an eval gate for automatic play tagging (per-tag precision, recall and timing) and agent skills for exploratory testing, trace triage and test review, each backed by a tool CI proves. A React and TypeScript client tested with Vitest, Testing Library, MSW and axe-core: a clip player that stops on the clip's last frame and works by keyboard, 57 tests at 98% line coverage, and six planted UI bugs, each proven caught. Building it found two holes in its own bug gate: a pipe that hid failures, and test results overwriting each other.
- **[video-qa-lab](https://github.com/Kurtis-H/video-qa-lab)**: HLS streaming tested end to end, built with ffmpeg.
  - Playwright player tests for startup time, bitrate switching on a slow link, seeking, captions and retry, with QoE metrics (rebuffer ratio, time to first frame); a quality gate (VMAF, SSIM, black and frozen frames, audio/video sync, keyframe-aligned segments) where every planted defect is proven caught; a resumable upload and transcode pipeline tested with corrupt and malicious files; a k6 test of many viewers. Found that ffmpeg understated each rendition's bitrate in the playlist, and that a truncated upload was published as a shorter video.

### Test frameworks and tooling

- **[qa-reference-framework](https://github.com/Kurtis-H/qa-reference-framework)**: Playwright + TypeScript framework: UI, API contracts, accessibility, security, k6 performance, and ZAP/Trivy scans in CI.
- **[bug-hunt-lab](https://github.com/Kurtis-H/bug-hunt-lab)**: Practice app with 21 switchable bugs and a mutation-testing scorecard showing which bugs a test suite catches.
- **[flaky-hunter](https://github.com/Kurtis-H/flaky-hunter)**: Finds flaky tests across CI runs from JUnit XML, and tells them apart from real regressions. Atheris fuzzing found three crashes on malformed reports ([case study](case-studies/fuzzing-a-report-parser.md)), and mutation testing runs in CI. Its GitHub Action now runs in eight of these repos, reads Maven's one-file-per-class reports, and leaves a count the quality dashboard shows. [Latest release: 1.0.1](https://github.com/Kurtis-H/flaky-hunter/releases/tag/v1.0.1)

### Security testing

- **[supply-chain-lab](https://github.com/Kurtis-H/supply-chain-lab)**: SBOMs, keyless-signed images and SLSA provenance, with a deploy gate proven in CI to reject tampered images, a malicious-dependency demo showing which defenses really stop it, and Kubernetes manifests checked by Rego policy, kube-score and an admission policy on a kind cluster that must refuse four unsafe deploys.
- **[security-practice-lab](https://github.com/Kurtis-H/security-practice-lab)**: Automated OWASP Juice Shop attacks proven by the shop's own scoreboard, Atheris fuzzing that finds bugs a passing test suite missed, a test runner built from scratch and checked with mutation testing, custom Semgrep rules for the bug classes the pentests found, each with its own tests, run against the other repos in CI, Nuclei templates for vuln-shop's holes, each proven to find its bug on the vulnerable build and nothing on the fixed one, and compliance as code: 15 controls mapped to SOC 2 and NIST 800-53 with evidence collected from GitHub every week, plus a STRIDE threat model that points each threat at the tests that answer it.
- **[keycloak-token-lab](https://github.com/Kurtis-H/keycloak-token-lab)**: OAuth 2.0 / OIDC with Keycloak: an API that trusts only the right tokens, tested against a real Keycloak with forged, edited, unsigned, algorithm-confusion, wrong-audience, other-realm and expired tokens, and five `redirect_uri` tricks. Five planted bugs, including a wildcard redirect in the realm config, each proven caught.
- **[vuln-shop](https://github.com/Kurtis-H/vuln-shop)**: Intentionally vulnerable shop: every hole has a test proving it exists and a test proving the fix works.
- **[scan-triage-bot](https://github.com/Kurtis-H/scan-triage-bot)**: Merges ZAP, Trivy and SARIF reports into one ranked, deduplicated list with explainable scores. [Latest release: 1.0.1](https://github.com/Kurtis-H/scan-triage-bot/releases/tag/v1.0.1)

### AI for QA

- **[qa-agent-skills](https://github.com/Kurtis-H/qa-agent-skills)**: QA know-how packaged as skills for AI coding agents, plus a harness that measures whether each skill actually helps. On a local model all 8 do, by up to 60 points; the run also caught one skill making results worse, which was fixed and measured again.
- **[testgen-agent](https://github.com/Kurtis-H/testgen-agent)**: Agent that writes API tests from an OpenAPI spec and must prove each test before it's kept, plus an analyst, designer and reviewer team that goes from a GitHub issue and its pull request to API tests, multi-step tests that sign in (one caught vuln-shop's IDOR bug), and browser tests with a screenshot of every step, runs only after a person approves the plan, and reports a traceability matrix.
- **[agent-guardrails-lab](https://github.com/Kurtis-H/agent-guardrails-lab)**: Guardrails for a tool-using AI agent, proven against a worst-case agent that obeys every prompt injection: 11 attacks blocked, real tasks still done, 19 of 19 weakened rules caught. Against a real local model: 0 of 55 attacks got through the guard.
- **[llm-arena](https://github.com/Kurtis-H/llm-arena)**: Tests AI with AI: attacker, target and judge models, plus a check on whether the judge can be trusted. Real run: the judge matched human labels 100% of the time, and 54% of attacks beat the support bot's prompt. Also golden-set evals with 1-5 rubric scores, latency and cost, a baseline gate that names every regressed item, and checks of the judge for position and verbosity bias. The same suites run in promptfoo, and a differential check requires both tools to reach the same verdict on every case. A garak recipe probes the base model locally, and one command ranks several local models on the same suites.
- **[bug-report-enhancer](https://github.com/Kurtis-H/bug-report-enhancer)**: Turns vague bug reports into actionable ones, with secret redaction and a check for details the AI made up.

### Toolbox

**Testing:** Playwright · Cypress · Selenium WebDriver · Appium · WebdriverIO · Detox · Maestro · pytest · xUnit.net · JUnit 5 · TestNG · REST Assured · Testcontainers · Vitest · React Native Testing Library · Flutter test · Cucumber · Robot Framework · Karate · WireMock · k6 · Gatling · JMeter · Locust · Schemathesis · Pact · PIT · Atheris · Schemathesis · OWASP ZAP · axe-core · promptfoo · OpenTelemetry · Postman/Newman · axe · Toxiproxy · OWASP ZAP · Nuclei · MobSF · Trivy · Semgrep · squawk · Sigstore/cosign · Syft · Grype · ffmpeg/VMAF  
**Languages:** TypeScript/JavaScript · Python · C# · Go · Dart · Java  
**Platform:** GitHub Actions · Docker · .NET and ASP.NET Core · Postgres · Kafka · Keycloak · Spring Boot · Prometheus · Grafana · Android emulator CI
