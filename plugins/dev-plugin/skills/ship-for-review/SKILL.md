---
name: ship-for-review
description: Drive an issue or a project to pull requests that are built, self-reviewed, green and proven, then stop for the owner to verify and merge each one. Use only when the owner asks to verify or merge the work themselves, or the issue or project says the owner does; otherwise use ship.
---

# Ship for review

Input: anything `ship` takes: a `TAT-n` id, a Linear project by id, name or description, or a
request in plain words. Everything runs as in `ship`,
steps 1 to 5 and its rule for asking the owner, and stops where `ship` would merge.

1. **Run `ship` steps 1 to 5**: find the work, build it with `implement`, self-review the PR,
   drive it green and resolve conflicts.
2. **Stop at the merge gate.** When every condition of `ship` step 6 holds except the owner's
   approval, leave the PR open and unmerged: no merge, no auto-merge, no merge queue.
3. **Hand it over** with one short message: the PR, what to verify and how (the command, the
   screen or the rig step), what the proof already shows, and anything not proven.
4. **Keep it ready** while it waits: answer the owner's review, fix CI that breaks, and resolve
   conflicts as in `ship` steps 4 and 5. Merge only when the owner says to.

In a project, go on to the next issue that does not need this PR merged first; an issue that
does waits for the owner's merge and is named as waiting in the report.
