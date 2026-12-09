# Fuzzing a report parser: three crashes in a tool that reads other tools' XML

**Project:** [flaky-hunter](https://github.com/Kurtis-H/flaky-hunter), a CLI and pytest plugin that reads JUnit XML from many CI runs and tells flaky tests apart from real regressions.

## The problem

flaky-hunter's whole input is files written by other tools: pytest, JUnit, Playwright, whatever a CI job produced. Its tests used the example reports I had, and those examples were all well formed. The rule it should keep is simple. **Any file either parses, or is refused with a clear error and skipped.** One bad file must never stop a run over hundreds of good ones.

## The change

A coverage-guided fuzzer, [Atheris](https://github.com/google/atheris), with a harness ([`fuzz/fuzz_parser.py`](https://github.com/Kurtis-H/flaky-hunter/blob/main/fuzz/fuzz_parser.py)) that writes arbitrary bytes to a file, parses it, and then runs everything downstream: the analysis and every report format (Markdown, JSON, text and the quarantine file). The only exception the harness accepts is flaky-hunter's own `ReportError`. Anything else is a crash.

The fuzzer starts from the real example reports and mutates them, keeping any input that reaches new code. That is why it gets past the XML parser quickly instead of producing noise.

## What it found

Within the first local runs, three inputs escaped as crashes. Each would have stopped a whole run instead of skipping one bad file:

| Input | What escaped |
|---|---|
| `<?xml version="1.0" encoding="uft-8"?>` (a misspelled encoding) | `LookupError` from Python's codec lookup |
| `encoding="utf-7"`, a real encoding the XML parser can't read | `ValueError` from the parser |
| One file with two suites, one timestamp with a time zone and one without | `TypeError` when the timestamps were compared to find the earliest |

The first two are a catch that was too narrow: the parser caught XML syntax errors but not encoding errors raised before parsing begins. The third is a real logic bug. Naive and timezone-aware datetimes can't be compared in Python, and nothing in the examples mixed the two.

## Fixing it

Each crash first became a regression test that failed: the two encodings as a parametrized "an unknown encoding is refused like any bad file", plus a CLI test that the run carries on past such a file, and a test with both kinds of timestamp in one file. Then the fixes:

- Encoding failures are now refused with `ReportError`, naming the file.
- Timestamps are compared as UTC, with a timestamp that has no time zone read as UTC.

After the fixes the fuzzer ran about a million inputs with no further crashes.

## Keeping it

CI now fuzzes for three minutes on every change, starting from the example reports. A crash fails the build and uploads the input that caused it, so it can be replayed locally and turned into a test.

## What I took from it

- **Example-based tests test the examples.** Every example report was well formed, so the tests never left the happy path for input.
- **The harness rule matters more than the fuzzer.** "Parse it or refuse it with our error" turned vague robustness into a check a machine can apply a million times.
- **Fuzzing finds the edges of other people's formats.** None of the three inputs is far-fetched: a typo, a legacy encoding, and two tools writing the same file.
