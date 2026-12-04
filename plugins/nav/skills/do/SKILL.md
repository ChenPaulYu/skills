---
name: do
description: "Implement decided fixes, features, or behavior-preserving refactors and verify them. Also check or update README, docs, and source headers against code. Use for an engineering approach before edits when asked."
---

# Do — implement, refactor, or reconcile explanations

Ground the request in the existing code and match verification to the agreed scope.

## Choose the workflow from the request

- **Behavior change or approach first:** Use the implementation workflow below. An approach-only request stays read-only until the user authorizes implementation.
- **Behavior-preserving refactor:** Read `references/refactor-protocol.md`. Explain the boundary and observable contract, establish a pre-edit baseline, and repeat the same checks on the final change. Keep existing public entry points and data compatibility. If actually dispatching a bounded worker, read `references/worker-dispatch.md` at dispatch time.
- **Docs or source headers against code:** Use `references/docs-render.md` and/or `references/header-render.md` for the requested surface. The `doc` shortcut below requests a full usage-documentation update. A check-only request writes nothing, including temporary generator output in the checkout. For an authorized update, account for the full requested batch, preserve dated history and plans, and verify generated content through its owner. Keep product code outside a docs-only change.

### `doc` — update the complete reader path

Treat a `doc` argument to this skill (for example, `/nav:do doc`) as an explicit
request to update README and all related usage documentation against current code.
Resolve the target from the user's project context and workspace binding, using the
current code checkout when no other project is named; resolve ambiguity before editing.
Default scope includes linked/nested user and developer guides, skill guidance and
documented examples that explain the public behavior, in their maintained formats.
Apply `references/docs-render.md` to inventory first, reconcile every scoped file,
verify examples/links, and report updated, checked/current, retained and unverified
documents with evidence and limits. An inventory or sampled review alone is unfinished.

Explicit modifiers take precedence: `doc README.md` narrows the update to that file;
`doc check` or "only check / do not edit" selects the read-only procedure. This
shortcut authorizes document updates, not product behavior changes or publication.

## Before the first edit: find the work item

Before an implementation or authorized update, apply **Development startup** in
`references/workspace-records.md`: resolve the local Home registry, sync its work
records, and check the code remote plus relevant GitHub PR/CI revisions.
For a connected project, open its `project.md`, read relevant retained docs for
current constraints and operative reasons, and search existing tasks and live legacy
work for the requested outcome, even for a small fix. Use the
user's explicit task or project pointer, or the **Locate before reading or
writing** section of `references/workspace-records.md` if the mapping is unclear.
The bundled `scripts/workspace --root <home> status <project>` can help.

Report the matched work item, a completed lookup with no match, a legacy fallback,
or an unavailable workspace. If two matches would change the work, resolve which
owns it before editing that part. If the configured workspace is unavailable,
report what could not be read and pause work that depends on its requirements.
For an unmapped project, check its established local tracking. After a lookup
with no match, a one-off fix may proceed under the existing authorization.

Before creating or updating project records or working artifacts, read
`references/workspace-records.md` to resolve the connected home and storage first. Read
`references/record-interface.md` and apply its pre-write ownership check; it also
defines metadata, dates, opening conclusions and Relations. This does not change the format of product docs or force legacy-board migration.

## Stance

- **Use the agreed outcomes as the entry gate.** A multi-item task can go directly
  through do. Read its deliverables, acceptance checks and linked decisions. Reconcile
  requested behavior, current evidence and any gaps before dividing the work.
  Reuse the matched work item. If no item exists and the work has multiple
  deliverables or needs resuming later, record it using the shared task convention.
- **Plan within execution.** For coupled changes, decide dependency order, existing
  owners, interface and compatibility impacts, and migration or rollback before
  editing affected paths. Scale the detail to risk. Ask only when a choice needs
  the user to settle scope, compatibility or a material trade-off. Continue
  independent authorized work if another item is blocked. Grounding, outcome
  coverage and verification design: `references/planning.md`.
- **Approach first, on request.** When the user asks to see or compare the
  engineering approach before building, or says not to implement yet, give the
  grounded approach in chat and stop there; the request authorizes no edits. When
  they ask to compare interface designs, follow **Comparing interface designs** in
  `references/planning.md`.
- **An open-ended target gets a finish line before work starts.** When the request is a loop with no checkable end ("keep optimizing until it's a 90", "finish everything left"), first state a short list of checkable completion criteria and separate the items only the user can do (logins, hardware, accounts, taste calls). Stop when the criteria pass or only user-owned items remain; hand those over as the remaining list instead of iterating on them.

### The kernel — 乙 always on, 甲 enforced

**乙 — awareness, continuous.** Watch cohesion, existing owners, and changed file roles. Length is an inspection signal, never an automatic split or rollback trigger. Surface unrelated structural concerns without expanding the task. Notice when the change enables a live LLM path or raises its fan-out/turn budget; account for that cost before exercising it.

**甲 — the enforced thin bracket.** Three beats, no artifact:

#### inject (→) — ground before you touch (cheap)
- **Check the Git baseline.** Identify the target branch and HEAD, inspect staged
  and unstaged changes and untracked files, and check whether commits cited by
  the Task belong to the target history. Resolve discrepancies before relying on
  the Task's code snapshot. Use the current checkout for bounded work that can
  coexist with local edits. Use a separate worktree when concurrent edits,
  comparison runs, or verification output need isolation. Confirm that the
  chosen worktree includes any local changes the task depends on. Decide whether
  the work needs its own branch from the user's or project's `## Git` rules. See
  **Git baseline and isolation** in `references/do-protocol.md`.
- `head -12` the file(s) the change lands in — role + `Reads` without reading the body. (No header? that's a rule-① smell; note it.)
- **grep the target domain for a reusable existing impl** before adding anything new — the single most common miss. A fresh execution re-implements what's already there (the canonical ADR-007 failure: a re-written `fillPath()` that already existed with important bucketing, shipped green-tested). Reuse it; don't add a parallel one.
- **CLI packaging/docs work:** check the package's command-entry contract before editing docs or wrappers (Python: `[project.scripts]`; Node: `bin`; Rust: installed binary name). Daily-use docs should lead with install-once → bare command; project runners (`uv run`, `npm run`, etc.) belong in the local-development path unless the tool is intentionally repo-only.
- Confirm placement — at BOTH scales: which existing module does this deepen, and which package/group does that module sit in? A change that widens a group's façade is the same grain decision one level up. If the honest answer is "it widens an interface / needs a new module", say so before writing.

#### execute — make the change
Write the behavior-changing code, placed per the inject pass. Keep structural preparation reviewable separately from new behavior. Prefer verbatim moves where sufficient; necessary internal rewrites must preserve the existing contract and have corresponding verification.

#### check (←) — four gates before "done"
1. **Header hygiene** — a new load-bearing file (≥150 LOC · domain leader · subsystem barrel) carries a header in the project's convention; a file whose role / main imports / load-bearing status changed has its header updated **in the same change** (stale header = lie).
2. **N+1** — did this add a second consumer of an inline util? Extract the primitive; don't ship the copy. Did it bypass a barrel/facade, or shove a new concern into one? Read the seam rule at *intent*, not as a wall. **N+1 fires on *values* too, in any *layer*** — a 2nd raw copy of a color / constant / config value (code OR CSS / prompt / config) = reference its owner, don't re-express it. And a *new* distinct design value must earn its distinctness vs the nearest existing one: a sub-JND near-duplicate is drift, not a new level/category (the justification is **perceptually vetoable** — a stated reason doesn't survive an imperceptible difference). This is the *cheap per-change half*; it's structurally blind to leakage that only shows in aggregate — the guarantee is `/nav:audit`'s value-leakage check ([ADR-003](docs/adr/003-nav-eight-rules.md)).
3. **Verify the outcome, preserved behavior and structure.** Check the new behavior through its
   affected entry-to-result path, cover nearby behavior a shared-path change could alter, and
   inspect ownership, reused paths, interface growth and duplicate logic in the diff. Component
   tests cannot alone prove wiring to persistence or delivery; build/typecheck alone cannot prove
   behavior. Choose checks that expose the likely failure: focused tests,
   type/lint checks, CLI input/output, integration checks, or a browser flow for interactions
   not covered automatically. Add or adjust tests when they provide meaningful regression
   coverage; reversible low-impact changes do not need tests that merely mirror implementation.
   Complete repository-required checks. Repeat or broaden only for new changes, failures, or
   unresolved concerns.

   **Honor existing authorization.** Run ordinary in-scope checks without re-confirming them.
   Before an unapproved external effect or additional paid-LLM run, describe the target and
   cost and obtain the missing authority. A previous approval for that same scope still counts.
   A fixed interaction count or general difficulty is not an approval boundary.

   **Report evidence and limits accurately.** If no suite exists, seek a reproducible runtime or
   input/output check. If adequate verification is unavailable, name exactly what is unverified;
   do not call it a pass or attribute a skip to the user unless they actually declined it.
   Record actual checks, relevant inputs/states, observed results and remaining limits separately
   from proposed checks. A newly discovered regression is additional evidence; do not claim the
   original verification plan already covered it.
   Tie results to the tested commit or to HEAD plus the scoped uncommitted diff.
   When an existing PR or CI run is relevant, check its tested revision and
   actual status before citing it. Leave publication and integration to nav-ship.
4. **Work-item sync** — in a connected workspace, update the original task's
   deliverable checkboxes, verification/limits and next action. Check a deliverable
   after its acceptance passes. Reuse live legacy work in place and preserve its
   existing progress format. A one-off fix can proceed without a new record. For
   durable tracking, follow `references/workspace-records.md`. Mark only verified work complete, then continue the next authorized
   ready item. Record blockers and proceed with independent items in scope. Keep
   progress in its owning record, including when a compatibility board is present.
   Update relevant existing docs when implementation changes their explanation or
   contract. Retain independently useful knowledge there within the authorized save
   scope; task-only details stay in the task, and small fixes require no new document.
   Use the thought-to-doc consolidation procedure in `references/record-interface.md`
   for linked working drafts; routine completion does not delete docs or legacy thoughts.
   When a legacy board still owns the work, update only the matching item in the
   same change with verified progress or completion and an evidence pointer.
   Use **Carry a decision into the next step** in `references/record-interface.md`
   to keep material evidence and the next action with the work item.

Scope decisions, ownership checks, and examples of risk-proportional verification: `references/do-protocol.md`.

## Companion skills

- **`shape-add`** — turn settled intent into deliverables with acceptance checks.
- **`/nav:audit`** — when you're not sure the placement is sound; a read-only shape check before you `do`.
- **`/seek:elicit` · `/seek:mockup`** — when the change isn't actually decided yet; converge first, then `do`.

## Communication style

- Explain in the user's language with simple, direct wording.
- Lead each reply with one plain sentence; use a metaphor when it clarifies the concept.
- Put precise technical detail after the plain explanation and only where it's needed.
