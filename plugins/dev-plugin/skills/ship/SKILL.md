---
name: ship
description: The default way to get work done — drive an issue, a whole project or a plain-words ask to merged pull requests on its own, self-reviewing, verifying and merging without waiting for the owner. Use whenever asked to build, fix, change, finish or work on something — a TAT-n id, a project id like P-TAT-n, a project's name, or a description of the work or project ("work on the always-live inputs project", "finish that camera stuff", "let's do the release channels work") — unless the owner asks to verify and merge it themselves (ship-for-review).
---

# Ship

Input: a `TAT-n` id, a Linear project (its `P-TAT-n` id, its name, or a description of it), or a
request in plain words. The work runs to merged
without the owner. `implement` says how each issue is built, reviewed and proven; this skill
says what happens around it and after the PR opens.

## When the owner verifies instead

Use `ship-for-review` for an issue when any of these holds, and `ship` for everything else:
- the owner asked to verify or merge it themselves, in this conversation or in the project's
  standing instructions;
- the issue, a comment on it, or its project or milestone description says the owner verifies
  and merges it;
- the change needs proof only the owner can give: a device, an account or a physical setup this
  session cannot reach, and no live check on the real app or rig stands in for it.

In a project, decide per issue: the rest of the project still ships on its own.

## Steps

1. **Find the work.** A `TAT-n` is one issue. A project is every open issue in it, taken in
   `whats-next` order: unblocked first, earliest unfinished milestone, the one that unblocks most.
   Find a project named or described in plain words among team Tatolab's Linear projects by its
   id, its name, or its description and issues; when one clearly fits, work it and say which one
   you picked, and when two fit equally, ask once which. A request in plain words that names no
   project is the issue that already covers it, or a new one filed with `file-issue` first; every
   PR names its issue.
2. **Build it** with `implement`, steps 1 to 9, to an open pull request whose gates, reviews and
   proof have passed.
3. **Self-review the PR as it stands on GitHub**: read the whole diff against the issue's
   **Done means** once more, as the reviewer the owner would be. Fix what you find before going
   on, and re-run the gates and reviews a fix touches.
4. **Drive it green.** Wait for CI on the latest commit by an event, never a sleep loop. Fix a
   real failure at its cause; re-run a failure only when its log shows it is unrelated to the
   diff, and name it in the PR. Answer each review comment by fixing it or saying in a reply why
   not. Never skip, disable or quarantine a test to get green.
5. **Resolve conflicts as they come.** Merge the base branch into yours (never rewrite history
   someone else pushed), resolve, and re-run the gates and the proof the resolution touches. When
   the resolution would keep an approach the base branch has replaced, rebuild that part instead.
6. **Merge** when every one of these holds on the latest commit, without waiting for the owner or
   holding a ready PR for ordering:
   - required checks are green and the branch is up to date with its base;
   - the review agents' verdicts are addressed and no review comment is open;
   - the proof `implement` step 8 asks for is in the PR body, from this commit or one whose diff
     since does not touch what it proved — including a live check on the real app or rig where
     the change reaches either;
   - nobody has asked for changes.
   Merge with the repo's usual merge method, never an admin override, and delete the branch.
7. **Close the loop.** Check Linear moved the issue to Done. A PR in another repo that waited on
   this one can go on now. In a project, take the next issue at step 1 until none is left, then
   report what merged.

## Asking the owner

Stop and ask only for what only the owner can do: credentials or an account, physical access to
a device, or a genuine product decision — materially different outcomes for the people who use
it, where a wrong guess wastes the work. Ask once, with your recommendation, and keep building
everything that does not depend on the answer. Everything else is decided here and stated in the
PR: an assumption, a side finding, a check that could not run and why.
