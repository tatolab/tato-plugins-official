---
name: drive-open-project
description: Confirm the machine's StreamLib runtime answers and that one named project on it is open and running, with a live `graph --project` round-trip, then use that project id on every following verb. Use at the start of a session against a running project — after `list-open-projects`, or whenever you are about to inspect, read a track, read logs, or capture evidence — and when the session needs a runtime of its own, isolated from the machine's. Wraps `tatolab projects` then `tatolab graph --project`.
---

# drive-open-project

Turns "a project is running" into "this project answers, and here is its id." A machine has one runtime and every verb reaches it through one fixed socket, so there is no target to pin — only the project. A `graph --project` call is the cheapest full round-trip, so it doubles as the health check.

## Steps

### 1. Find the project
```bash
tatolab projects
```
Read the `ID` of the row you want (see `list-open-projects`). Only a `running` project with a node count is loaded.

### 2. Health-check it
```bash
tatolab graph --project <project id>
```
A JSON graph (the project's whole graph, every comp it places with its nodes and their `id`s, links, states, metrics, and the `machine` name) means the project is drivable. A project answers from its load while its nodes are still `Pending`; it is running once every node's `components.state` is `Running` — poll until it is when you have just opened it. A non-zero exit means it is not drivable:
- `no runtime is running on this machine: nothing answers at <socket>` — no runtime serves this user. Start one (below), or the machine's service.
- `no project with the id `<id>` is loaded in this runtime` — re-read `tatolab projects` (a `closed` or `failed` project is not loaded).

### 3. Use the id for the rest of the session
Pass the same project id to every later verb: `graph --project <project id>`, `logs --project <project id>` and `clock <project id>` (`inspect-live-graph`, `read-live-track`, `capture-project-evidence`); `close` and `rm` take the project's directory (`close-open-project`).

## A runtime of the session's own

The machine's runtime belongs to the owner: its recorded projects, its state directory, and the machine lock. A session that needs a runtime to open its own project in — a worktree build, a change under test — starts an isolated one from the test-only build instead of stopping or reusing the machine's:

```bash
cargo xtask build-runtime --machine-directories-under-a-test-root
export TATOLAB_TEST_MACHINE_ROOT="$(mktemp -d /tmp/tl-XXXXXX)"
( TATOLAB_TEST_LOOPBACK_HTTP_PORT=14446 target/tatolab-runtime/bin/tatolabd > "$TATOLAB_TEST_MACHINE_ROOT/tatolabd.log" 2>&1 &
  echo $! > "$TATOLAB_TEST_MACHINE_ROOT/tatolabd.pid"
  wait $!; echo $? > "$TATOLAB_TEST_MACHINE_ROOT/tatolabd.exit" ) &
```
The pid and, once it ends, the exit status land in files, because a later Bash call cannot `wait` on a process an earlier one started.

On Windows, in PowerShell, with the same build:

```powershell
$root = (New-Item -ItemType Directory "$env:TEMP\t$(Get-Random -Maximum 9999)").FullName
$env:TATOLAB_TEST_MACHINE_ROOT = $root; $env:TATOLAB_TEST_LOOPBACK_HTTP_PORT = "14446"
$tatolabd = Start-Process target\tatolab-runtime\bin\tatolabd.exe -PassThru -WindowStyle Hidden `
  -RedirectStandardOutput "$root\tatolabd.out.log" -RedirectStandardError "$root\tatolabd.log"
$tatolabd.Id | Set-Content "$root\tatolabd.pid"
```

- The test-only build moves the machine lock, the state directory and the runtime directory — the local API socket among them — under `TATOLAB_TEST_MACHINE_ROOT`, so it runs beside the machine's runtime and re-loads none of its recorded projects. Keep the root short, under `/tmp`: socket paths must stay under 104 bytes. On Windows the local API is a named pipe, and a short root keeps its iceoryx2 names within their limit.
- A test build never binds the machine's loopback HTTP port, 4446: it binds `TATOLAB_TEST_LOOPBACK_HTTP_PORT`, and on Linux binds none without it. Pick a free port when another session runtime holds 14446. It runs no relay; a project that sends a port dials the relay its `MoqGateway` names (`read-live-track`).
- Drive it with its own `tatolab`, `target/tatolab-runtime/bin/tatolab` — an installed `tatolab` on PATH is a release build and reaches the machine's runtime instead. It refuses to run without `TATOLAB_TEST_MACHINE_ROOT`, and only reaches this runtime with the same value. Shell state does not persist between Bash calls, so set it on every call that runs a verb.
- Set every project setting on `tatolabd`, not on `tatolab open`: the runtime loads a project and starts its node interpreters with its own environment, never the caller's (`STREAMLIB_CAMERA_DEVICE=/dev/videoN target/tatolab-runtime/bin/tatolabd …`).
- Poll `tatolab projects` until it answers (`No projects in this runtime.`), then open (`tatolab new` opened its own already, and a second open is refused): `tatolab open --dir <project>` records the project in this root's state directory, queues its open, running, prints the action it queued and returns; the project id `tatolab projects` lists is the one the later verbs take. `tatolab logs -f --project <project id>` follows its records; Ctrl-C ends the following, never the project.
- It is a test build, never a release. The fixture drivers under the engine's `tests/fixtures/` and `packages/*/tests/` run on it too, each start under a scratch root of its own and the test loopback HTTP port 14446 (`STREAMLIB_FIXTURE_TEST_LOOPBACK_HTTP_PORT` overrides it), with a fixture `moq-relay` of their own on 14443 (`STREAMLIB_FIXTURE_RELAY_PORT`), so a driver needs no stop of the machine's runtime. End this runtime first (`close-open-project`): a rebuild replaces the lend its node interpreters borrow and the binaries in `bin/`, whichever kind it builds. The devices are still the machine's — one consumer per `/dev/videoN`.
- End it with `close-open-project`, then delete the root.

## Notes
- To drive the runtime from an MCP host instead of the CLI: `claude mcp add tatolab -- tatolab mcp`, or `claude mcp add tatolab -- ssh <machine> tatolab mcp` for another machine's runtime. A tool about the running project names it by its project id (`project_id`); a tool about one comp's graph names the comp by its asset UUID (`comp`), which `list_comps` answers; `graph` takes `comp` optionally — a comp's asset, or a project id for the whole project's graph; `open_project`, `reload_project`, `close_project` and `remove_project` take the project's `project_directory`, `create_project` takes one optionally (a new folder under `~/tatolab-projects` without it), and `list_open_projects` takes none. No token. MCP observes the graph and the logs; `open_viewer` holds a node's output port open for a viewer on this machine, naming the node by its `id`, and what a port carries off the machine is read as a track its project sends.
