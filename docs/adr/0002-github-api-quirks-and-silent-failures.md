# ADR 0002: Handle known GitHub API quirks and silent failures explicitly

Date: 2026-12-01
Status: Accepted

## Context
Several GitHub API behaviors are non-obvious and, if unhandled, lead to
silent data loss or incorrect retries:

- GraphQL calls (`gh repo`/`gh issue` subcommands, `gh api graphql`) can
  return HTTP 200 / exit 0 with an error body when rate limited. REST reads
  never do this, and REST response bodies (check-run output, commit
  messages, run titles) may legitimately contain the words "rate limit"
  without actually being rate limited, so only GraphQL bodies are
  structurally parsed for errors.
- A write (issue create, comment, repo edit) can fail on our side (timeout,
  rate-limit response) after GitHub already stored it server-side. Blindly
  retrying risks duplicates; blindly giving up risks under-reporting
  success. The fix is to read the state back before deciding.
- A worker that is stopping (first Ctrl-C) must not keep retrying through a
  back-off window; it should resolve quickly so the drain finishes.
- A trigger comment posted to re-scan is considered "already landed" if a
  matching comment appears within a small time margin before `now`, to
  absorb clock skew between this machine and GitHub.
- On a repo with Issues disabled, the issue *list* endpoint answers HTTP 200
  with `[]` even when issues exist (only a single-issue GET returns 410).
  An empty list therefore proves nothing on a disabled repo.
- `gh` always emits UTF-8; without forcing `encoding="utf-8"` explicitly,
  Windows decodes subprocess output with the active ANSI code page, and an
  undecodable byte can leave `stdout` as `None`.
- When an org access check already failed, a lookup error's cause is cheap
  to disambiguate for logging purposes (`org_list_failed` vs.
  `org_inaccessible`) with one extra read, done only on the error path.

## Decision
Encode each quirk as explicit logic at the point it matters, rather than as
best-effort retry everywhere:
- `_graphql_error_text` / `_looks_silently_rate_limited` parse GraphQL bodies
  specifically; REST bodies are never substring-matched for rate-limit text.
- `create_trigger_issue`, `comment_trigger_issue`, and `close_issue` never
  blindly resend a non-idempotent write; each re-checks server state first.
- `Throttle._acquire_stopping` skips budgets/back-off once `STOP` is set.
- `find_trigger_comments_since` uses a fixed margin (`COMMENT_SINCE_MARGIN_SECONDS`)
  before "now" when checking for an already-landed comment.
- Delete mode always toggles Issues on/off for repos reported disabled,
  rather than trusting an empty list from them.
- All `subprocess.run` calls pass `encoding="utf-8", errors="replace"`.
- The org-access check on a failed repo lookup is deferred until needed.

## Consequences
- More code paths per write than a naive implementation, but no duplicate
  issues/comments and no false "it worked" / "it failed" reports from known
  GitHub/OS quirks.
- Anyone adding a new mutative call must apply the same "read back before
  retry" discipline or risk reintroducing duplicates.
