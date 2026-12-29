---
name: audit
description: "Judge a codebase's structure with evidence, read-only. Load before any opinion on whether code is healthy, messy, maintainable or ready for a feature, even if you already read the files: 架構健康嗎, 撐得住嗎, 你覺得結構怎樣. Making the change is /nav:do."
---

# Deep-module audit

Assess a codebase's shape, not its bugs: do narrow interfaces hide real complexity, and can a
new reader, human or agent, find their way? Report what works, what drifts and what is broken.

## Choose the mode

| Request | Mode |
|---|---|
| General health check | **1.** One pass over all domains. If the code looks large or legacy (many domains, no headers, no barrels), finish, then offer mode 3. |
| "Can it carry this feature or spec?" | **2.** Gap analysis over only the domains it touches. |
| "Deep audit", "徹底掃描", or an accepted offer | **3.** One sub-agent per domain. It costs N× a normal audit, so run it only when the user chose it. |

A quick opinion mid-conversation still gets evidence, at the size of the question: a few cited
findings in chat, without the full report.

**Mode 3 dispatch:** one message, multiple `Agent` calls; `subagent_type=Explore` — read-only is the point — each brief per `references/deep-sweep.md`. Reconnaissance sub-agents default to cheap tier (`model: sonnet`); they return evidence, and judgment stays with this session.

## Rules

- **Describe each load-bearing file in one sentence without reading its body.** Having to
  enumerate, guess or list more than six imports is itself a finding. Keep these self-assessed
  struggles separate from graded findings (✓ / ⚠ / ❌).
- **Cite a path, and lines where useful, for every finding.** Mark weak evidence `(uncertain)`.
  A threshold is a reason to look, not a verdict.
- **Any stack.** Run the universal checks everywhere, add stack heuristics when detected, and
  say when none applied.
- **Read-only.** Changes go to `/nav:do`. Ask the user about missing intent.
- **Name what was skipped or sampled.** Silent truncation reads as full coverage.

Check tables, thresholds, the full process and commonly misjudged findings:
`references/modes-and-checks.md`. Report template: `references/output-format.md`.
