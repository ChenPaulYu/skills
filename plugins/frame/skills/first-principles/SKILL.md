---
name: first-principles
description: "Rebuild an answer from what must be true instead of what is usually done. Load before answering why something is needed at all: 從第一性原理想, 為什麼一定要, 從頭想一次. Splitting mixed concerns is /frame:orthogonal."
---

# First principles — rebuild from what must hold

Use this pass when the user asks to reason from first principles or challenge assumptions;
a hard question alone does not summon it.

1. Name the conventional answer and the assumptions it inherits.
2. Separate base truths from habits: physical or mathematical limits, definitions, and
   verified constraints of this problem can ground the answer. Test each assumption with
   “must this hold, or is it usually done?” Check factual claims and label uncertainty.
3. Rebuild from those base truths without steering them toward a preferred answer.
4. State the result and where it agrees with or diverges from convention. Do not invent
   a novel conclusion merely to make the exercise appear useful.

Show enough reasoning for the user to check the conclusion, proportional to the stakes.
Explain unfamiliar terms briefly. Use an analogy only if it makes the result clearer.
An analysis-only request writes nothing and authorizes no implementation; otherwise return
to the larger task's existing scope.

Read `references/protocol.md` for an example or a suspected reasoning failure.
