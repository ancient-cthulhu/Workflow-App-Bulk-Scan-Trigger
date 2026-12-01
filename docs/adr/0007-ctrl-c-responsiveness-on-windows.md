# ADR 0007: Short polling interval for Ctrl-C responsiveness

Date: 2026-12-01
Status: Accepted

## Context
`_drive_workers` waits on futures from a `ThreadPoolExecutor` while staying
able to react to a Ctrl-C promptly so the run can stop cleanly (cancel
unstarted work, let in-flight workers finish their current write, restore
any Issues toggles, and still write a CSV row for everything touched).
`concurrent.futures.wait` with no timeout does not reliably surface
`KeyboardInterrupt` promptly on Windows.

## Decision
Poll `wait_futures(pending, timeout=0.5, return_when=FIRST_COMPLETED)` in a
loop instead of waiting without a timeout, trading a small amount of busy
polling for responsive Ctrl-C handling across platforms, Windows included.

## Consequences
- The run loop wakes up at least every 0.5s even when nothing has
  completed, which is negligible overhead against the multi-second/minute
  pacing elsewhere in the script.
- Lowering the timeout further would improve responsiveness marginally at
  the cost of more wake-ups; 0.5s was chosen as an adequate balance, not
  measured precisely.
