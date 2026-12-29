---
name: do
description: "Change code or docs and prove it works; pick up the next task. Load before any edit, including a small follow-up fix in a file you already know: 處理一下, 修好, 加一個…, 重構, 更新 README, 接著做下一個. Review is /nav:audit; commit or merge is /nav:ship."
---

# Do — implement, refactor, or reconcile explanations

Ground the request in existing code, make the change, and prove the outcome.

## Choose the path

| Request | Path |
|---|---|
| Small, decided fix | **Find the owner → Change → Check** below. No reference is required. |
| Several deliverables, or work to resume later | Same steps, plus **Tracked work**. |
| "Do the next one" / keep working while the user is away | **Pick the next task** first. |
| Approach first, or "do not implement yet" | Give the grounded approach in chat and edit nothing. Use `references/planning.md` for coupled work or to compare interface designs. |
| Behavior-preserving refactor | `references/refactor-protocol.md`: name the contract, run a baseline, repeat the same checks at the end. |
| README, docs or source headers | `references/docs-render.md` / `references/header-render.md`. Leave product code alone. |

**Docs scope.** A bare `doc` argument means README plus all related usage docs: inventory
first, reconcile each file, and report updated, checked, retained and unverified ones.
`doc <file>` narrows it to that file. A check-only request writes nothing, including
temporary generator output in the checkout. Keep dated history and plans as they are.

## Find the owner

- **Work item.** Follow the repo's pointer to its work records, or use the task the user
  named, and look for one covering this request. Read its scope, acceptance and linked
  decisions, and reuse it. No match: a one-off fix proceeds without a record. If two match
  and the choice changes the work, settle which owns it first. If the configured records
  home is unavailable, say so and pause only what depends on it.
- **Git.** Check branch, HEAD, and staged, unstaged and untracked changes. Work around local
  edits. Use a separate worktree when work must be isolated, and confirm it contains any
  local change you depend on (`references/do-protocol.md`).
- **Code.** Skim the header of the files you will touch, then grep the domain for an existing
  implementation. Reuse it; a parallel copy is the most common miss. If the honest placement
  widens an interface or needs a new module, say so before writing.

## Change

- Settle dependency order, compatibility and rollback before editing coupled paths. Ask only
  when the user must settle scope, compatibility or a real trade-off; continue independent
  work meanwhile.
- Keep structural moves reviewable apart from new behavior. Report unrelated problems
  instead of fixing them.
- An open-ended target ("until it's a 90", "finish everything") first gets a short list of
  checkable finish conditions. Stop when they pass or only user-owned items remain.
- When dispatching a worker, read `references/worker-dispatch.md`.

## Check

1. **Outcome.** Exercise the changed path from its real entry to its result, plus nearby
   behavior a shared change could alter. Build or typecheck alone proves neither. Add a test
   when it guards a real regression; run the checks the repo requires.
2. **Ownership.** A second consumer of a utility, constant, color, prompt or config value
   uses its owner instead of a copy. The diff bypasses no facade.
3. **Explanations.** Update a header, README or doc in the same change when its role, imports
   or contract changed. A new load-bearing file gets a header in the project's convention.
4. **Authority.** Run ordinary in-scope checks without asking. Before an unapproved external
   effect or extra paid-model run, state target and cost and get approval; earlier approval
   for the same scope still counts.
5. **Report.** Say what was checked, on which commit or diff, what happened, and what remains
   unverified. Check a PR or CI run's tested revision before citing it. Publishing belongs to
   `/nav:ship`.

## Tracked work

Before resuming, run **Development startup** in `references/workspace-records.md`. Update the
original task as you go: check a deliverable only after its acceptance passes, and record
verification, limits, blockers and the next action. Human acceptance stays open until the
human gives it. If a legacy board owns the item, update that item in place. To create a
record, first read `references/record-interface.md`. Progress lives in one record.

## Pick the next task

Read the project's priorities, tasks, fresh Git state and last verification. Take the
highest-priority item that is ready and already authorized, and say why you skipped any above
it. A saved idea, a priority or a planned task is not permission to build. Continue to
another item only if the request covers the queue. Stop when what remains needs the user, or
when a check keeps failing without a new diagnostic step.
