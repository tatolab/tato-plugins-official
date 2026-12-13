---
name: list-open-projects
description: List the open projects the machine's one StreamLib runtime holds — preparing, running, failed, closing or closed — so you can pick one by its project id before running any other control verb. Use when you need to know what is running — after opening a project with `tatolab open` / `tatolab dev`, when a verb refuses a project id, or any time you must find the project id every other verb takes. Wraps `tatolab projects`.
---

# list-open-projects

The entry point for every control-verb workflow. A machine runs one runtime, `tatolabd`, and every open project on it loads into that one runtime as one graph placing each of its comps — each Python node still runs in its own helper process; `tatolab projects` asks the runtime which projects it holds. Every verb reaches the runtime through one socket at a fixed path, `local-api.sock` in this user's runtime directory (`$XDG_RUNTIME_DIR/streamlib/`, else `/tmp/streamlib-<uid>/`), so no verb takes a target flag. A runtime on another machine is reached by running the verb there (`ssh <machine> tatolab projects`).

## Steps

### 1. List the projects
```bash
tatolab projects
```
An aligned table, then a line under it per failed project saying why it failed:

```
ID                       NAME    STATE    NODES  PROJECT
camera-project-3f2a9c    camera  running  4      /home/me/camera
lab-project-0a1b2c       lab     running  6      /home/me/lab
old-project-9f8e7d       old     closed   -      /home/me/old
```

- `ID` — the project id, `<folder>-project-<hash>` over the resolved project directory, which `clock`, `graph --project` and `logs --project` take; `open`, `close`, `reload`, `dev` and `rm` take the project's directory. Running the same project again keeps it, and another checkout of the project gets another.
- `NAME` — the display name. It is a label, never an address.
- `STATE` — `preparing` (an open or load is under way), `running` (loaded and running), `failed` (its load failed, or it was implicated in the runtime's last two crashes in a row or unable to re-load at its start), `closing` (a close or `rm` is under way) or `closed` (unloaded by `tatolab close`, until `tatolab open`). An open project runs: there is no stopped or paused project. Every project the runtime opens is recorded and comes back on every start of the runtime until `close` or `rm`.
- `NODES` — the loaded graph's node count, every comp's nodes together; `-` when the project is not loaded.
- `PROJECT` — the project directory; `-` for a record an earlier runtime wrote, which is listed `failed` until `rm` forgets it.

A project is the running unit. Its comps are graph assets under `comps/<name>.comp.json`, placed into the one graph the project runs; a comp whose document fails to read is left out with why on the project, and the other comps run. `tatolab call list_comps '{"project_directory": "<dir>"}'` lists a project's comps by their asset UUIDs.

### 2. Read the outcome
- **A `running` row with a node count** — that project is loaded; hand its id to `drive-open-project`.
- **`No projects in this runtime.`** — the runtime answers and holds nothing. Open one with `tatolab open --dir <project>`; it prints the action it queued and returns.
- **`no runtime is running on this machine: nothing answers at <socket>`** — no runtime is up for this user. The machine's runtime runs while Tato Studio is open, or as `tatolabd` in a terminal — the owner's to start; a session that needs a runtime of its own starts the test-only build instead (`drive-open-project`). When another user holds the machine, the refusal names them.
- **`preparing` / `closing`** — a queued action is working on the project. Read the row again once it has run.
- **`closed` / `failed`** — not running. `tatolab open --dir <project>` opens a closed one, and `tatolab reload --dir <project>` retries a failed one that is open; `tatolab rm --dir <project>` forgets it.

## Notes
- No flags. `tatolab projects` takes none.
- No token: the socket is created `0600`, so only the user the runtime serves can reach it.
- `tatolab graph` with no `--project` returns every open project's graph under the machine's name — use it when you need topology, not just names (`inspect-live-graph`).
