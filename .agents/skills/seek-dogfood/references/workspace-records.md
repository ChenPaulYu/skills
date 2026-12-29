<!-- GENERATED from plugins/shape/references/workspace-records.md by scripts/build-manifests.mjs; do not hand-edit. -->

# Workspace records — where work lives and who owns it

A task owns its progress, verification, blockers, reasons and next action. A project entry
supplies purpose, constraints and the user's priorities; its state is read from its tasks and
Git, never copied into a second board. Before creating anything, apply `references/saving.md`.

## Locate before reading or writing

Resolve the home in this order:

1. A path the user or repository instructions name.
2. The local registry (`WORKSPACE_CONFIG` or `~/.config/agent-workspace/config.json`):
   `scripts/workspace connection resolve <checkout>` returns the home, project and repo alias.
   Pass `--project` / `--repo` when a checkout is shared; an ambiguous checkout has no
   implicit project. A matching remote or folder name alone does not select a clone.
3. Without a registry, the home's own adapter or legacy pointer.
4. Without any mapping, the repo's existing blueprints, plan, TODO or handoff files plus Git.
   Say that you used this fallback.

A configured but unavailable or invalid home is a reported blocker for saving, not permission
to pick another store. Never substitute the home repo's HEAD for the code repo's. Ordinary
reads and saves do not register, migrate or scaffold anything; `shape-tend` does that on
request. Read the home's own instructions and storage policy. Report whether you found
**standard**, **readable non-standard** or **no** records, and leave non-standard ones as they are.

## Layout

`workspace/<project>/project.md` is the only entry. Create only the folders you need:

| Record | Path | Status | Holds |
|---|---|---|---|
| idea | `ideas/<topic>.md` | saved, exploring, closed | Whether to do something, why saved, when to revisit |
| task | `tasks/<topic>.md` | planned, active, paused, blocked, done, cancelled | Goal, scope, deliverables with acceptance, progress, verification, blockers, next action |
| doc | `docs/<topic>.md` | draft, current, superseded | Retained project knowledge, decisions, reasons |
| thought | `thoughts/<topic>.md` | draft, closed | Working exploration with `retention: working` and an exit condition |
| mockup | `mockups/<topic>/mockup.md` | draft, selected, shelved, superseded | What was compared, the pick and why, artifact path |
| probe | `probes/<topic>/probe.md` | planned, active, concluded | Claim, method, evidence, verdict (may be inconclusive) |

Artifacts sit beside their owning record; a task's evidence goes in `tasks/<topic>/`. Code and
runtime fixtures stay in the code repo. A link or hash does not preserve an artifact the user
asked to save (`references/development-artifacts.md`).

`project.md` frontmatter: `id`, `title`, optional `uuid`, `repositories` and `priorities`
(record IDs in the user's order). A repository alias maps to `{remote: <credential-free URL>}`,
or `{local_uuid, anchor: <commit>}` for local-only Git, or a legacy path. Do not add
`index.md` or `state.md`.

Any status may be `unverified` for imported work whose state is not established; keep the
source's claim separately. Report an unknown status rather than discarding the record.

## What each record authorizes

- An idea, priority, positive mockup reaction or status question creates no task and no
  permission to build. A task stays `planned` until authorized execution begins.
- Create a task for decided work that needs durable tracking, after searching for an existing
  owner. A one-off fix needs none.
- Keep debugging symptoms in the task's `## Observations`: what was seen, the hypothesis, the
  evidence, the next check. Split a task only when a part needs its own owner or completion.
- Private project docs live in the home; contributor docs stay in the code repo. Do not keep
  the same text in both.

## Development startup

Before resuming tracked implementation, run
`scripts/workspace connection start <checkout>`. It fast-forwards the home when safe, fetches
the code remote without moving your branch, and reports ahead/behind, open PRs and CI. If the
project is not registered that way, do the same checks by hand. Status-only requests skip this.

Read the reported SHAs, local changes, PRs and run results before choosing work. A branch that
is behind needs a safe update or a stated reason to stay. Never automatically stash, reset,
merge diverged history, rebase or force-push. Report failed, pending and absent CI as
different things, and name anything you could not check.

## Updating and closing

Re-read the record before editing; preserve unrelated content, live reasons and conflicting
evidence. A task is done when its acceptance passes. For an experience or design outcome that
includes the relevant human's own judgment, recorded with its exact scope and kept separate
from automated checks. An engineering check that fails later does not reopen accepted work
unless it shows a concrete product problem or a missed gate.

On closing, look at linked mockups, probes and docs: update only relations and statuses the
evidence supports. Closing never expires docs, reclassifies thoughts or authorizes deletion.

**Retention.** All docs are retained, whatever their status. A working thought may retire only
through the consolidation procedure in `references/record-interface.md`. Thoughts without
`retention: working` and leftover `plans/` are legacy: readable, protected, and moved only in
a migration the user selects.

**Old shapes.** When `check` lists `migrations`, list the affected records and what would
change, ask once, and migrate only on a yes. Never migrate as a side effect, and do not repeat
a question the user has answered.

## Reader

The bundled workspace script needs `uv`. It reads and prints JSON; it changes no
record. If it cannot run, read the files directly and say so.

```sh
sh "<loaded-skill>/scripts/workspace" --root "<home-repo>" status <project>
```

Other commands: `projects`, `show <project> <id>`, `search <project> "<terms>"`,
`graph <project>`, `review <project>`, `check [<project>]`, and
`view <project> --output <new-html-outside-home>`. `review` flags and old dates are leads, not
verdicts. A `view` export contains private record text; serve it on localhost only.
