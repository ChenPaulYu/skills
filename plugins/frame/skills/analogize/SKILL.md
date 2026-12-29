---
name: analogize
description: "Explain something that is not landing, in plain words with a checked analogy. Load before re-explaining: 看不懂, 聽不懂, 白話一點, 用比喻, ELI5. A guided tour of a whole subject is /frame:unfold; a one-line definition needs no skill."
---

# Analogize — explain through a checked comparison

Make an understood concept easier to grasp without giving the reader a false model.

1. Ground the target in the actual mechanism, source, or evidence. Resolve gaps in your
   own understanding before translating it into an analogy.
2. Draw two or three candidates from models the reader already holds: the source's own
   examples first, then domains the reader is known to work in or care about, then common
   everyday experience. An analogy from a domain the reader doesn't know adds a second thing
   to learn (assimilation — `references/protocol.md`). Map parts and relationships, not just
   surface resemblance; choose the best structural fit among familiar candidates. Keep this comparison
   internal unless the user asks to see alternatives.
3. Deliver the plain point, the chosen analogy, and the detail needed to use it. Briefly name where
   the analogy stops holding; keep the caveat proportional to the explanation.

On an ELI5 request, first reduce the target to one core idea that assumes no prerequisites,
then analogize that idea.

Use this deliberate pass when a concept is not landing or the user requests an analogy.
Ordinary clear explanations do not require loading it. Scale the output to the question.
An analysis-only request writes nothing; return to already-authorized work when appropriate.

Read `references/protocol.md` only for worked examples or troubleshooting a weak mapping.
