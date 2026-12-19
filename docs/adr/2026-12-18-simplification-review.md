# Simplification review: what was changed and what was left alone

Status: accepted, 2026-12-18

## Context

The script grew from 2,943 to about 3,400 lines through runner-aware pacing, org rotation, `--no-wait`, delete-at-scale and all-org discovery. The goal of this review was to remove unnecessary complexity without changing behavior for the three use cases (trigger, `--rescan-existing`, `--delete`) or for either auth mode (PAT on `main`, GitHub App on `feat/multi-org-github-app-auth`).

## How behavior was checked

A differential harness ran 32 CLI scenarios against the release before the audit (`0959582`, App auth `4f7a035`) and the current code. The scenarios cover create, dry run, org file, org/repo file, repo file, wildcard, stale days, Veracode skip, rescan, delete with every filter, resume, injected timeouts, rate limits, and bad input. Each run used the same fake GitHub and Veracode, and the harness compared the exit code, CSV rows, every GitHub write in order per repo, the final GitHub state, and the auth environment on each call.

Result: identical in all 32 scenarios, in PAT mode and App mode. The only differences are reads from approved changes: runner-pacing polls of `actions/runs`, a repo list limit of 100,000 instead of 1,000, and proactive rate-limit checks that follow the higher call count.

## Changed

- `--delete --veracode-skip-existing` runs again, as it did originally. It warns instead of refusing, because refusing broke an existing CLI workflow.
- Removed `_looks_silently_rate_limited`. It has had no callers since the original release.

## Left alone, and why

| Component | Why it stays | Risk of simplifying |
|---|---|---|
| `main()` (375 lines, complexity 89) | Splitting it would be a rewrite. The order of flag validation decides which error a user sees, and about 40 branches have no scenario coverage. | Changed error precedence or exit codes |
| `_process_create_repo`, `_process_delete_repo` | Duplicate protection, Issues toggle and restore on every path, re-checks inside the create gate | Duplicate scans, repos left with Issues enabled |
| `InflightTracker`, `CreateGate`, `Throttle` | Runner pacing, the per-org circuit breaker, org rotation, GitHub secondary-limit budgets | Hammering GitHub or runners, orgs stalling for hours |
| Per-command retries, read-back on timeout, `--resume` | Idempotency and checkpoint recovery | Duplicate issues or comments, lost progress |
| `COST_SEARCH` and the search budget in `Throttle` | Unreachable since issue lookups moved off search, but `GH_SEARCH_PER_MIN` is documented and printed at startup | Breaking a documented env var and output line for no runtime gain |
| `fetch_veracode_profiles` | Public name since the original release; `main` no longer calls it | Breaking anyone who imports the script |
| Separate create and delete summary printers | Users and log parsers may read the stdout format | Changed output |

## Future work

- Splitting `main()` only after there is a scenario for each validation error.

## Auth merge

The App branch is merged into `main`, giving one script for both auth modes, as in the bulk integrator. The App is used when `GITHUB_APP_ID` and `GITHUB_APP_PRIVATE_KEY` are set; otherwise the PAT is. PyJWT is imported only on the App path. With PyJWT not installed, PAT mode is identical to the previous `main` in all 32 scenarios.
