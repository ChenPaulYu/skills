# ADR-010 — Frame family charter and presentation

Status: accepted · updated 2026-12-29

## Decision

`frame` is the understanding family: reasoning lenses (`first-principles`,
`orthogonal`), an explanation form (`analogize`) and a guided walkthrough
(`unfold`). It is independent of nav and shape and feeds shape only when
the user asks or continuation is already authorized. A new member needs recurring-use
evidence and must force a check the default omits. Frame answers in chat without
artifact files, except where a form needs one. Presentation scales to the question:
technical terms are allowed, analogies are optional outside `analogize`, and there is
no compulsory closing metaphor or banned-word list. `unfold` goes skeleton first, one
layer per turn, with no fixed level count or state file.

## Evidence and alternatives

- `draw` was retired on 2026-12-29 (owner decision): one recorded use in three months, and
  its job was covered by the model's own diagrams, dedicated diagram tooling and
  `seek:mockup`. Its form table lives on inside `unfold`.
- `tinker` was retired on 2026-12-29 (owner decision). In a blind comparison of eight page
  pairs from two models, votes with and without it split 17 to 15: models already build a
  working page when asked. Its discipline lives on inside `unfold`, which now keeps the rule
  visible because hiding it was the recurring fault. `analogize` won 29 to 16 and stays on watch.
- A standalone ELI5 skill was rejected; `analogize` is that door.
- Fixed levels or gates for walkthroughs were rejected as ceremony.
- Speculative lenses (`invert`, `second-order`) were dropped for lack of use.
- A lens that only says "think harder" was rejected: it forces no check.
- Sibling-skill calls inside `unfold` were rejected; see ADR-006.
