# ADR 0001: Serialize and pace issue creation/comment writes

Date: 2026-12-01
Status: Accepted

## Context
GitHub's issue-creation limit is undisclosed and fails silently (the API
returns success but the issue never becomes visible). GitHub also requires
at least a 1 second gap between mutative requests, and separately meters
"content" writes (issue create/comment) tighter than other mutations: a
`PATCH state=closed` on an issue is a mutation but creates no content, so it
should not be charged against the content/minute or content/hour budgets the
way a create or comment is. `--paginate` walking every page in one `gh`
process can also legitimately take longer than the default 60s subprocess
timeout on busy repos, so that call gets its own longer timeout.

Creating hundreds of trigger issues at once queues hundreds of Actions jobs
that can outlive the job/token lifetime (6h hosted, up to 24h self-hosted)
before the Veracode queue drains them.

## Decision
- Serialize every issue create/comment globally behind `CreateGate`, gated by
  `--create-interval`, `--batch-size`, and `--batch-pause`, regardless of
  `--workers`.
- Hold `CreateGate`'s lock across the pacing sleep itself (not just around the
  check), so creations are strictly serial even under concurrent callers.
- Cost-model closes (`COST_CLOSE`) as a mutation but not as content, while
  creates/comments use `COST_CONTENT`.
- Give `--paginate` reads (`PAGINATE_TIMEOUT = 180s`) more time than other
  reads (`SUBPROCESS_TIMEOUT = 60s`).
- Cap in-flight scans with `--max-inflight`, tuned to the org's real
  concurrent-scan capacity, independent of creation pacing.

## Consequences
- Bulk runs are deliberately slow (creation-bound by `--create-interval`,
  not by `--workers`); this is intentional pacing, not a performance bug.
- Any future write type must be classified against this cost model
  (content vs. plain mutation vs. close) or it will be throttled incorrectly.
