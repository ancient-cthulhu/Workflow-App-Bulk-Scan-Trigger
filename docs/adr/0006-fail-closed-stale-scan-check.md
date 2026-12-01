# ADR 0006: Fail closed when the stale-scan lookup itself fails

Date: 2026-12-01
Status: Accepted

## Context
`--stale-days` skips repos that already have a recent Veracode check run, to
avoid re-triggering scans unnecessarily. The lookup for "when was this repo
last scanned" can itself fail (API error, missing default branch, unparsable
response). If a failed lookup were treated the same as "never scanned," the
script would trigger a scan on exactly the repos it could not evaluate,
which is the opposite of a safe default when the point of `--stale-days` is
to avoid redundant scans.

## Decision
`get_last_veracode_check` raises `CheckLookupError` on any lookup failure
instead of returning a sentinel that could be confused with "no scan
history." Callers catch it and record the repo as `failed_stale_check`
(skipped and counted as a failure) rather than proceeding to create an
issue.

## Consequences
- A flaky check-runs API call reduces scan coverage for that run (the repo
  is skipped, not scanned) rather than risking an unwanted re-scan.
- `failed_stale_check` rows need operator follow-up (re-run, investigate)
  since the script will not retry the stale check automatically outside
  `--resume`.
