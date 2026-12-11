---
type: Defect
resource: ../../src/coderag/registry.py
title: A dead row paged hourly, and no command could remove it
description: Twenty rows pointing at deleted temp directories re-failed on every sweep, so the two-sample rule pages forever. `doctor` named them, `--prune` reached only stores, and the recorded fix was editing projects.json by hand. `HEALTH_FAILING_CAP` is 20, so the alert was saturated with junk and could not have shown a real failure.
tags: [registry, alerting, pruning]
generated: { by: claude/opus-5, at: 2026-08-24T00:00:00Z }
sources:
  - id: cli
    resource: ../../src/coderag/cli.py
    title: "src/coderag/cli.py"
  - id: prune
    resource: ../../src/coderag/prune.py
    title: "src/coderag/prune.py"
  - id: server
    resource: ../../src/coderag/server.py
    title: "src/coderag/server.py"
  - id: doctor
    resource: ../../src/coderag/doctor.py
    title: "src/coderag/doctor.py"
---

# The loop that could not be exited

A session running in a temp directory reads its host's SessionStart card. The card says the
directory is in no indexed project, and tells the session to call `index`. It does. The directory
is deleted when the run ends.

`index_project` then raises `FileNotFoundError` for it, and `_drain` records the error.
`reconcile_all` re-enqueues every enabled row on the hourly sweep. So the row fails at every
check, clears both samples of [the two-sample
rule](../constraints/a-fleet-alert-decides-on-two-samples-not-on-a-count.md), and pages every hour
for as long as the row exists.

Nothing could end it. `doctor` printed `MISSING` and counted a problem. `--prune` walked only
unclaimed store directories. `log.md` records the previous occurrence being cleared by "releasing
both dead rows by hand", which is not a procedure — it is the absence of one.

The second-order harm is the one worth keeping: `HEALTH_FAILING_CAP` is 20 and the failing list had
reached exactly 20. The alert was full. A real project failing at that moment would have been
invisible in the very message sent to say something was wrong.

# Why the fix is a key list and not a predicate

`forget(keys)` removes named rows and nothing else, and it never reads the disk. That is the
explicit-removal rule `registry.py`'s module docstring states, and the reason for it is recorded
there. The version of `load()` that pruned on a missing path wiped 236 rows when a caller ran it
in-process against the real state. Three things are indistinguishable from a deletion at the
moment of the read. They are an unmounted volume, a repo moved for ten seconds, and a member
behind a broken symlink.

So the judgement lived in `doctor --prune`, where a human invoked it, and `forget` only executed
it. On 2026-08-30 [a row leaves on a delete
event](../decisions/a-row-leaves-on-a-delete-event-and-never-on-a-scan.md) added the one case a
human need not judge: the watcher saw the deletion happen. The predicate is still refused, and
`forget` still takes keys. `doctor --prune` still owns every row nobody was awake for.

One `_mutate()` write for the whole set, which is not tidiness. `_rotate_backup` stamps to the
second: twenty per-row `release()` calls overwrite one backup, and what survives as the restore
point is a half-pruned registry.

# The gate is the claim, not the error

`--prune` keeps a missing row when a root that still names it exists on disk. That claim is another
project's configuration, and the member is behind a broken symlink or an unmounted volume rather
than gone.

It is deliberately not gated on `last_error`. The hourly sweep clears `last_error` on the next
success. So a rule that reads it makes `--prune` depend on where in the hour it was run. That is
the same property that forced the alert onto two samples instead of one field.

# Silencing the card did not stop it, because the engine says the same thing

The host's SessionStart card was made silent under `TMPDIR` and a live run afterwards still
produced ten new rows. The transcripts name the surviving source: `search` refuses an unindexed
root with *"call index(root='/tmp/…') first"*, and the model does exactly that. The card was one
of two mouths.

The engine cannot close the other one. Refusing a temp root — in `search`'s message, in
`tools.index_project`, anywhere — reds this repo's own suite, because every fixture project is a
`tmp_path` directory. A throwaway agent workdir and a test fixture are the same object, and no
predicate here separates them.

What does separate them is the caller. Whoever creates a directory it will delete knows that at
creation time. `coderag forget <path>` exists for it to say so. The harness pairs the two:
`internal/livecap/runner.go` forgets the workdir in the same defer that removes it. The row is
gone while the directory still exists, which is the only moment at which removing it is
unambiguous. `--prune` can act only afterwards, and afterwards is when the page has already fired.

# The freed store leaves the way every other store leaves

The forget runs before the store walk, so a row's directory becomes unclaimed and exits through
`prunable_stores()`, which already holds the lock and honours `PRUNE_MIN_IDLE_S`. No second
`rmtree` over a calculated set. Both fleet-wide index wipes in this engine's history came from
one, and [prune racing the daemon](prune-raced-a-store-the-daemon-was-writing.md) is the same
lesson from the other direction. The idle-gate arm of `test_prune_forgets_a_row_whose_directory_is_gone` is what
reds if anyone adds one back.

# `--prune` still cannot reach a row that has no recorded device

2026-09-04, measured on the live registry. Four dead rows paged hourly for twelve hours.
`doctor --prune` ran, freed 49 unclaimed stores and 147 MiB, and kept all four. `doctor` printed
them as `MISSING ... (unknown)`.

`prune.verdict` answers `unknown` when `entry.dev` is falsy (`src/coderag/prune.py:107`), and
`doctor.run` forgets only a row whose verdict is `deleted` (`src/coderag/doctor.py:47`). So a row
with no recorded device is unprunable, permanently, whatever the filesystem says.

That gate is right. The recorded device is what separates a deleted repo from a mount point left
standing after its volume went away, and without it there is no evidence to decide on. The defect
is not the gate. It is that the population it excludes is large and nothing reports it:

**136 of 503 rows carry `dev: 0`.** `registry.claim` writes `disk.device(key) or entry.dev`, so a
row gets a device only from a claim whose `stat` succeeded after `disk.device` existed. Every one
of those 136 becomes a permanent hourly page the moment its directory is removed.

`coderag forget <paths>` is the only exit, and it is the one that cleared these four. That is the
same manual step this concept opened by calling *"not a procedure -- the absence of one"*.

Both candidate repairs were taken, on the same day.

`registry.record_devices()` fills the field for a row whose path is present, and `server._sweep`
calls it hourly. It empties the population without weakening the verdict, because a device read on
a live path is exactly the evidence the gate wants. All 136 rows on this fleet were present and
occupied, so one pass cleared every one of them and the count is now 0 of 499.

The guard is the *occupied* test, and it is the whole reason this is a backfill and not the wiping
predicate again. An unmounted volume leaves its mount point standing as an empty directory. To
write the underlay's device onto that row would have a later verdict call an intact repository
`deleted`. So an empty directory is left blind, and stays blind, and `doctor` now prints the
`coderag forget` line for every missing row the verdict cannot judge.

A row already missing when the backfill runs cannot be filled: its device is gone with it. Those
stay `unknown` forever, and the printed command is their only exit. That is the residue this
concept keeps.
