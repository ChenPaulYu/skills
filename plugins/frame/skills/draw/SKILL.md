---
name: draw
description: "Pick the right picture and medium for something already understood, then make it. Load before drawing any diagram, including quick ASCII in chat: 畫出來, 用畫的, 用圖比較好懂, 架構圖, 流程圖. Comparing undecided designs is /seek:mockup."
---

# Draw — choose the picture, then what carries it

Make something already understood land for someone else. Two decisions, in this order.

## 1. Which form?

Name the question the reader will put to the picture, then draw that. Fuller vocabulary:
`references/forms.md`.

| Their question | Form |
| --- | --- |
| In what order does it happen? | flow chart, only if it branches |
| Who talks to whom, and when? | sequence diagram |
| What state is it in, and what changes it? | state diagram |
| What accumulates, what expires? | stepper over time, or playback of one real run |
| Where does each thing live? | map with fixed positions; containment when it nests |
| What uses what? | node-edge graph with the main path weighted |
| What kinds are there? | grouped map |
| How is this different from what I know? | side-by-side (two) or small multiples (a series) |
| Which should I pick? | matrix; a decision tree only if the criteria are ordered |
| How much, how many, what trend? | chart that encodes by position or length, never area |

## 2. Which medium?

The cheapest one that carries the form wins; "it would look nicer" is no reason to escalate.
Grammar and limits of each: `references/media.md`.

| Medium | When |
| --- | --- |
| Terminal ASCII | small, needed now, read in the conversation |
| Markdown table or list | the form is a matrix or a list |
| Mermaid | a flow, sequence or state diagram someone else opens on GitHub |
| D2 | same, but you control the rendering; never for a map or CJK in ASCII export |
| diagram-design plugin | a static keeper with an audience, where editorial quality matters |
| Annotated real output | the log, response or tree already exists and is legible |
| Interactive artifact | operating it changes visible state; use `/seek:mockup`'s build steps |

## Gates

- **Draw only relationships.** Independent items are a list.
- **Mark the one thing worth remembering.** Equal emphasis everywhere says nothing.
- **Show the main point without a click.** Fold detail, never the headline.
- **Name things by what the reader does with them** (a command, a call, a path), not by
  architectural category.
- **Thread one example through it**, small but real enough to need the mechanism.
- **Look at the rendered result before delivering.** Say "reload" if they had it open.

Still choosing between designs? Use `/seek:mockup`. Is the idea hard rather than the structure?
Use `/frame:analogize`.
