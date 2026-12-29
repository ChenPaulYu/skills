<!-- GENERATED from plugins/shape/references/record-interface.md by scripts/build-manifests.mjs; do not hand-edit. -->

# Record interface — how a saved record reads

Apply `references/saving.md` first; this page matters only once there is a reason to save.
`references/workspace-records.md` owns location, types and statuses. Keep an existing record's
language and shape; this is not permission to reformat legacy files.

## Choose the owner first

Search the project's titles, bodies and links for the same question or work, and update that
record. Create a new one only when it has independent value. Reusable conclusions go in a doc,
exploration in a thought, progress and task-only reasons in the task. Each section must serve
its record's purpose; link other material to its owner instead of adding a catch-all section.

## Shape

1. **Frontmatter:** `id`, `type`, `title`, `status`, `created`, `updated`, `links`.
2. **Opening:** at most three short lines: what this is, the current conclusion or open
   question, and the next action if any.
3. **`## Relations`:** the visible links. Then details, reasons, evidence, artifacts.

Give each work card one checkable condition for leaving active use. A task closes when its
acceptance passes; an idea when a named decision settles it; a probe when its check yields a
verdict. A mockup used only for choosing retires once the decision has an owner; one that
guides implementation stays until the build has been checked against it. A mockup may carry
`preview_url`; a localhost URL is a temporary view, not a saved copy.

```markdown
---
id: example-task
type: task
title: Copy a saved excerpt
status: planned
created: 2026-11-18
updated: 2026-11-18
links:
  - relation: implements
    target: example-doc
---
# Copy a saved excerpt

> Let readers reuse a saved excerpt with its source reference.
> Next: verify the copy action on a saved excerpt.

## Relations
<!-- relations: derived from frontmatter.links -->
| Relation | Record |
|---|---|
| implements | `example-doc` (write a real relative Markdown link here) |
<!-- /relations -->

## Goal and scope
## Deliverables and acceptance
- [ ] Copy the exact passage and its source.
  - Accept when the copied link opens the correct source.

## Progress and verification
## Next action
```

Omit empty optional sections. With `links: []`, write `No relations recorded yet.` under
Relations.

## Links and dates

- `links` owns the edges; the table is derived from it, so edit `links` and refresh the table.
  Targets are record IDs, or paths in a legacy project without IDs. If the two disagree, trust
  frontmatter and report it.
- Use a relation that states the real connection (`extends`, `tests`, `implements`,
  `supported_by`, `supersedes`, `blocked_by`), read from source to target. Store each edge
  once. Never invent a parent; an unlinked idea is valid.
- `updated` moves for substantive changes, not formatting. Preserve `created`. Use `null` for
  an unknown original date; never substitute the file time or import date.
- Git holds history. Keep live reasons, unresolved questions and useful rejected alternatives
  in the record; add no changelog section or dated copies.

## Carry a decision into the next step

- **Open:** name the missing judgment or observation. A choice suits `seek-elicit`, something
  to see suits `seek-mockup`, a measurable claim suits `seek-probe`, a built feature suits
  `seek-dogfood`.
- **Decided:** put the change and its acceptance in the task, reusable rationale in a doc.
- **Built or checked:** put results, limits and the next action in the original task.

Continue already-authorized work; otherwise suggest at most one next action.

## Consolidate a working thought into retained knowledge

Within authorized tidying only. Account for every conclusion, live reason, useful rejected
alternative, evidence pointer, uncertainty and open action. Move reusable knowledge to a doc
and task context to its task. For a whole-record move, keep the ID and dates and change the
type and status without inventing acceptance. Repair inbound links, Relations and project
entries, then re-read the destination: a clean graph does not prove the content arrived.

Retire the thought only when everything has a named owner, links resolve, recovery is verified
and deletion is authorized; otherwise leave it and report the gap. Docs and legacy thoughts
are outside ordinary tidying.

## Verify a retained write

Before reporting a record saved, re-read each card you created or changed, then run:

```sh
sh "<loaded-skill>/scripts/workspace" --root <home> check <project> --records workspace/<project>/tasks/<topic>.md
```

List every changed card after `--records`, fix findings within scope and rerun. Supporting
files and `project.md` are not cards. Without `--records`, format findings are advisory. The
checker proves format, not truth; check facts and coverage yourself.
