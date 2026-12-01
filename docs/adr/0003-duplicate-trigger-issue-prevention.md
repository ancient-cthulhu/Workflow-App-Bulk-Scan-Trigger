# ADR 0003: Prevent duplicate trigger issues via direct reads, not search

Date: 2026-12-01
Status: Accepted

## Context
An earlier version used `gh issue list --search` to find an existing open
trigger issue. GitHub's search index lags behind writes, so a just-created
issue could be briefly invisible to both the duplicate check and the
read-back verification, which produced real duplicate issues on re-runs and
false `failed_silent_block` results.

Separately, `--max-inflight` needs to know how many scans are queued or
running in the org's central repo, including runs this process just started
that are not yet visible in the Actions API (write landed, run not yet
listed). Matching a queued/in-progress Actions run to a repo relies on the
run's display title/name containing `org/repo`.

## Decision
- Query open issues directly via `GET /repos/{owner}/{repo}/issues?state=open`
  (paginated), filter out pull requests, and match the title exactly. Never
  use the search endpoint for this check.
- `InflightTracker` tracks reserved-but-unconfirmed slots per repo
  (`_reserved: repo -> (org, confirmed_at)`), where `confirmed_at is None`
  means the write is still pending. A slot stops being double-counted once
  its run becomes visible in the Actions API (title contains the repo name)
  or a grace period elapses.
- `_RUNS_JQ` pulls `total_count` plus one JSON string of
  `display_title + name` per run specifically so a run can be matched back
  to the repo that triggered it.
- `_CHECK_RUNS_JQ` filters check-runs to only those named `veracode*`
  (case-insensitive) before returning timestamps, since check-run output can
  otherwise contain unrelated text.
- `_ONE_REPO_JQ` is kept shape-compatible with `_REPO_JQ` so single-repo and
  org-listing lookups produce interchangeable repo dicts downstream.

## Consequences
- Duplicate-prevention now depends on read consistency of the REST issues
  list (not search), which is adequate for this use case.
- The in-flight slot bookkeeping adds state that must be kept correct if the
  reservation/confirm/release lifecycle is ever changed.
