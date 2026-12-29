# Picture — choose the form by the learner's question

| Their question | Form | Only when |
|---|---|---|
| What happens next? | flow chart | it branches or loops; draw loop-backs and label forks with their condition |
| Who talks to whom, and when? | sequence diagram | the actor changes between steps; split past about seven messages |
| What state is it in, what moves it? | state diagram | history changes the response; mark initial and terminal states |
| Where does each thing live? | map, nested boxes for containment | keep positions fixed across later layers; at most three levels |
| What uses what? | node-edge graph | the dependency shape is the lesson; weight the main path |
| What kinds are there? | grouped grid | two levels: families and members |
| Which should I pick? | table, deciding dimension first | a decision tree only if the criteria are ordered |
| What accumulates or expires? | stepper over time | something overflows or ends |
| How is it different from what I know? | side by side; small multiples for a series | same scale in every panel; mark the row with no counterpart |
| How much, what trend? | chart by position or length | never encode by area |
| Just show me it happening | playback of one real run | fixed stages, one path lit, a distinct return path and end |

Independent items are a list, a single fact is a sentence, and a straight sequence is a
numbered list. If a real log, response or directory tree already shows it, annotate that.

Use the cheapest medium that carries the form: ASCII or a table in chat, Mermaid in a document
read on GitHub, interactive HTML only when operating it changes visible state. Mark the one
thing worth remembering, show the main point without a click, name things by what the learner
does with them, and look at the rendered result before delivering.
