---
name: close-open-project
description: Close a project on the machine's StreamLib runtime with `tatolab close`, or forget it with `tatolab rm`, then confirm with `tatolab projects` that it shows `closed` (unloaded, its camera / GPU claim released) or, after `rm`, is gone — and end a runtime the session started for itself. Use when done driving a project — to free a `/dev/videoN` camera for another consumer, release the GPU, or clear a recorded project before opening a fresh one. Wraps `tatolab close`, `tatolab rm` and `tatolab projects`.
---

# close-open-project

Ends a project's work without touching the runtime. The machine's runtime stays on, as a service does; it has no shutdown verb. A project leaves it only by `close` or `rm`: ending the `tatolab dev`, `tatolab logs -f` or MCP connection that opened or follows it leaves it running.

## Steps

### 1. Close or remove it
```bash
tatolab close --dir <project directory>
```
Queues the close of the project (`--dir` defaults to the working directory) and prints its action id at once (`<action> queued: close of <project>`); the project shows `closing` until the close has run, then `closed` — unloaded, every node instance and device claim released, its files and `.venv` kept — and it stays closed across the runtime's restarts until `tatolab open` runs it again from scratch. Closing is how a project stops; a project runs and closes as a whole, never one comp of it.

```bash
tatolab rm --dir <project directory>
```
Queues the removal of the project (`--dir` defaults to the working directory): it is unloaded and forgotten, closed or failed included. No file is deleted. To drop one comp, delete it (`delete_comp`) or move its graph document out of `comps/`, then `tatolab reload`.

Ctrl-C on `tatolab dev` or `tatolab logs -f` ends only the following; the project stays open, so `close` or `rm` it as above.

### 2. Confirm it is gone
```bash
tatolab projects
```
A closed project shows `closed` with `-` nodes; after `rm` no row remains. A project no longer loaded has released its camera and GPU work for the next run or another worktree.

### 3. End a runtime the session started (only that one)
Never stop the machine's runtime on your own — it is the owner's, and other projects live in it. Before a fixture driver that needs it down (they refuse while it answers), ask the owner; then stop it — Quit in Tato Studio, or Ctrl-C a `tatolabd` in a terminal — and start it again the same way once the fixture ends. A runtime the session started for itself (`drive-open-project`, the test-only build) ends by a signal, and must end cleanly:
```bash
tatolabd_pid="$(cat "$TATOLAB_TEST_MACHINE_ROOT/tatolabd.pid")"
if [ ! -f "$TATOLAB_TEST_MACHINE_ROOT/tatolabd.exit" ] \
    && [ "$(ps -o comm= -p "$tatolabd_pid")" = tatolabd ]; then
  kill -INT "$tatolabd_pid"
fi
```
A present `tatolabd.exit` means it already ended, and its pid may since name another process — so it is signalled only while it has not exited and the pid is still a `tatolabd`.
Wait up to ~15 s for `$TATOLAB_TEST_MACHINE_ROOT/tatolabd.exit` to appear and read the exit status it holds: `0` is a clean stop; `124` means its watchdog abandoned a project's teardown; a runtime that needs `kill -9` is a finding, not a flake. Then delete its `TATOLAB_TEST_MACHINE_ROOT`.

On Windows nothing sends a signal: ask the process to close, which its hidden window answers with the same shutdown, and never pass `/F`:
```powershell
taskkill /PID (Get-Content "$env:TATOLAB_TEST_MACHINE_ROOT\tatolabd.pid")
```
In Git Bash it is `taskkill //PID`, as `/PID` becomes a path there. `The engine is shut down` in its log is the clean stop. Needing `/F` is a finding.

## Notes
- One camera consumer per `/dev/videoN` — unloading the project that opened it is what frees the device.
- A runtime refuses to close nothing: `close` of a project that is not open, or `rm` of a project it does not hold, is refused, naming the projects it does hold.
