# ADR 0004: CSV audit trail safety and resume semantics

Date: 2026-12-01
Status: Accepted

## Context
The script writes a timestamped CSV audit trail of every repo touched.
Three risks needed explicit handling:
- Opening a spreadsheet tool (Excel/Sheets) on the CSV can execute cell
  contents as formulas if a cell starts with `=`, `+`, `-`, `@`, tab, or
  carriage return — a CSV-injection risk for any repo/org name or action
  string that happens to start with one of those characters.
- `--resume` needs to know which previously-written rows represent finished
  work (so they are skipped) versus work that should be retried. A
  `_restore_failed` suffix on an action means the underlying operation
  (e.g. `created`, `deleted`) succeeded but a secondary cleanup step (the
  Issues-enabled restore) failed — that base action's meaning should still
  count as terminal for resume purposes, with manual follow-up needed only
  for the restore.
- The output CSV must never silently clobber a previous run's audit trail.

## Decision
- `_csv_safe` prefixes any string cell starting with one of the formula
  trigger characters with a leading `'` before writing; `_csv_unsafe`
  reverses it when reading a `--resume` file back in.
- `TERMINAL_ACTIONS` lists the base action names that represent finished
  work; `is_terminal_action` strips a trailing `_restore_failed` before
  checking membership, so e.g. `created_restore_failed` still resumes as
  done while being visibly flagged for manual Issues cleanup.
- The CSV output path is resolved and the "already exists" check happens
  before any GitHub API call is made, so a mistaken re-run fails fast
  without having made any writes.

## Consequences
- Any new terminal action added to the CSV schema must be added to
  `TERMINAL_ACTIONS` or `--resume` will retry already-finished repos.
- Consumers of the CSV (spreadsheets, scripts) must be aware that
  formula-prefixed cells carry a leading `'` that may need stripping.
