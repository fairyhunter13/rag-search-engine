---
type: Constraint
resource: ../../src/coderag/watch.py
title: "`watching` answers for one project, and arming lands seconds after registration"
description: The `index` reply's `watching` field used to be thread liveness. That is true the moment the watcher starts, and says nothing about whether this project's inotify watches exist. It is `watch.armed(project)` now, which is membership in the armed set. The rebuild lands up to WATCH_POLL_MS plus ~5 s after registration, and a write inside that window is gone for good.
tags: [watcher, inotify, tools]
generated: { by: claude/opus-5, at: 2026-08-20T18:10:00Z }
sources:
  - id: tools
    resource: ../../src/coderag/tools.py
    title: "src/coderag/tools.py"
---

Registration sets a flag. The watcher thread rebuilds its set on its own poll. Between the two,
inotify holds no watch on the new project, and inotify replays nothing. So a create or delete in
that window is not late. It is lost.

`watching: watch.watching()` reported thread liveness, so it was `True` immediately and for every
project at once. A live test that read it as "safe to write now" wrote into the blind window and
then waited 300 s for a change that was never observed.

`watch.armed(project)` answers the question actually being asked. The discriminator for it is that
the thread must be alive across both halves of the assertion while the answer still changes:
`tests/test_watch.py::test_a_live_thread_is_not_the_same_answer_as_this_project_being_watched`.

`armed` reports the watches, not the decision to build them. The first version set it where the
loop decided to rebuild, which is seconds before the first watch exists. A fixture waiting on it
wrote into exactly the window it was waiting out, and the live write test timed out at 300 s
again.
`_intent` is what the change-detector compares against. `_armed` is set only after the watcher's
first yield, which is when watchfiles has the watches in place.

Consequence for tests: any live fixture that writes into a freshly registered project must poll
`index(...)["watching"]` first. It must not assert it synchronously right after `index` returns.
`tests/test_live_federation.py` asserts it under `until(...)` for that reason.
