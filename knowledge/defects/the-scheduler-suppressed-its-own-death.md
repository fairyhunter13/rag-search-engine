---
type: Defect
resource: ../../src/coderag/server.py
title: The scheduler suppressed its own death, and it is the one failure no registry row can carry
description: "`contextlib.suppress(Exception)` around the hourly sweep and the per-tick watcher rearm dropped the exception with no log line. The sweep is what would have written the registry row. So a freshness mechanism that raised every hour left `/healthz` green and every project reading clean."
tags: [observability, scheduler, alerting, resolved]
generated: { by: claude/opus-5, at: 2026-08-23T01:40:00Z }
sources:
  - id: test-server-tools
    resource: ../../tests/test_server_tools.py
    title: "tests/test_server_tools.py"
---

# The one error with nowhere to be recorded

Both scheduler jobs ran inside a bare `contextlib.suppress(Exception)`. The intent is right,
because one bad job must not stop the timer. That is the same reason the indexer catches per-job.
But the indexer logs the traceback and calls `record_error` before moving on, and this dropped it
fully.

That makes the sweep the worst place in the daemon for a swallowed exception. `record_error`
writes against a project, and the sweep is what walks projects. If `federation.sweep` or
`index.reconcile_all` raises, no project is reached, so no row is flagged. Every enabled row keeps
its last successful state, and `last_error` stays null across the fleet.

The freshness mechanism can be dead for weeks while `/healthz` reports 0 failing. The per-tick
`watch.start()` has the same shape. A watcher thread that fails to start on every tick leaves the
fleet with no inotify at all and nothing said.

This is strictly worse than
[the ephemeral `last_error`](a-failure-that-resolved-itself-left-no-trace.md) that preceded it.
There the evidence was erased in the hour. Here it was never written, and the alert built on
those counters could not have seen it either.

# What covers it now

`_guarded` logs the traceback and records the failure under the job's name. So a watcher that
recovers does not clear a sweep that is still dead. `/healthz` returns `scheduler_errors`, and the
health check folds them into the failing set as `scheduler:<job>`. The same two-sample persistence
rule as a project, described in [a fleet alert decides on two
samples](../constraints/a-fleet-alert-decides-on-two-samples-not-on-a-count.md).

Four tests, each confirmed against the old suppression rather than only against the fix. The
recording arm and the `/healthz` arm both fail when the exception is dropped. The per-job clearing
arm fails when one key is used for both. The fourth holds the property the suppression existed for
in the first place. A raising job must not stop the timer.
