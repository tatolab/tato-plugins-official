---
name: inspect-live-graph
description: Dump a running StreamLib project's live graph — nodes by id and name, ports, links, the machine's name, states, and metrics — as JSON, to use as ground truth before reading one of its ports. Use when you need the current topology of a running project: to find a node's `id` for a viewer or a track address for `read-live-track`, to learn the exact port names a node publishes on, or to diff the graph across a change to a project's code. Wraps `tatolab graph`.
---

# inspect-live-graph

The read-only ground-truth verb. Everything else keys off names that only the live graph knows — node names and port names, which with the project id form a port's address, `<project id>/<node>/<port>`. Never guess these; dump the graph and read them.

## Steps

### 1. Export the live graph
```bash
tatolab graph --project <project id>
# or every open project at once:
tatolab graph
```
With `--project`, the result is that project's whole graph, every comp it places with its nodes: `project_id`, `clock` (only when not real time), `nodes`, `links`, and `machine` (this machine's name). Without it, `{machine, projects: [...]}` holds every open project's graph. One comp's own level is read with `tatolab call graph '{"comp": "<comp asset>"}'`, by the asset UUID `list_comps` answers.

### 2. Read what you need out of it
- **Node names** — each node's `name`, which instances the runtime actually stood up, and under which `type`. A name is cast to lowercase URL-safe (`name="Front Camera"` is `front-camera`; a defaulted `CameraSource` is `camerasource`, a second one `camerasource-2`).
- **Port names** — the exact input / output port names each node declares under `ports`, as the runtime reports them rather than as the source reads.
- **Links** — each end is rendered right-anchored: `{node, port}` in this graph. A link never reaches another project: a project reads another's port as a track at a relay, through a `MoqTrackReceive` node.
- **Port addresses** — a port is `<project id>/<node>/<port>`: the project id (`project_id`), the source node's `name`, and its output port under `ports.outputs`; `<machine>/<project id>/<node>/<port>` names the same port with `machine` in front. A viewer opens it by the node's `id` (`open_viewer`); off the machine it is a track only when a `MoqTrackSend` reads it, at the address its `MoqGateway` and `MoqTrack` configs name — feed that to `read-live-track`.
- **States / metrics** — confirm a node is `Running` and moving data (non-zero counters) rather than merely instantiated.

### 3. Save it when it is evidence
To freeze the topology for a PR or a before/after diff, redirect to a file (`graph` has no `--output` flag) — only when no node's config carries a secret (see Notes); otherwise read it in a pipe and record what you read:
```bash
tatolab graph --project <project id> > /tmp/graph-before.json
```
For a full evidence bundle (graph + tracks read + logs), use `capture-project-evidence`.

## Notes
- Pure read: `graph` never mutates a project.
- `graph` renders every node's config, secrets included (a WHIP or WHEP endpoint carries its key in the URL). Read such a graph in a pipe; never save or attach it.
- A non-zero exit is a refusal or transport error, not an empty graph — a runtime holding no projects still returns valid JSON with an empty `projects`. See `drive-open-project` for the refusals.
