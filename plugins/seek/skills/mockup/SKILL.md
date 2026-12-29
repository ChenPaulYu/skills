---
name: mockup
description: "Build a clickable comparison so the user can see and try options before choosing. Load before sketching any screen, layout or interaction, even in chat: 做個 mockup, 做幾個版本, 先看再決定. Building the chosen one is /nav:do."
---


# Mockup — make the choice tangible

Identify the decision and the interaction that exposes it. Ground the comparison in
the real app, states and supplied data. Read the user's UI preferences and project
design canon before choosing presentation. Label simulated effects; use actual data
for waveforms, metrics and claims.

**Changing an existing screen:** capture it first, then build from its real markup,
components and tokens, and show the current screen beside the alternatives. Change only
what the decision is about; restyle only when style is the question.

Build the smallest interactive artifact that lets the user try the same case in each
alternative. Make the decision-critical success, failure and cancel behavior run.
Preserve state on rejected operations and avoid suggesting that a preview default
is the user's choice. Keep irrelevant controls and styling out of the comparison.

Serve a clickable URL and verify the rendered interaction, using faithful input at
the relevant viewport. Look at the result yourself before handing it over: crowding,
misalignment, clipped text, blank areas, and drift from the captured screen. Fix those
first, then give every link in one message. Read `references/browser-check.md` when driving a browser.
A file or screenshot alone does not establish an operable comparison.

Keep temporary comparisons in session scratch. The selected behavior and reason
belong in the existing task or decision when the user asks to save or an authorized
handoff requires them. Use `references/saving.md`. Retain the artifact itself only
when the request or a concrete future comparison needs it.

Stop exploring after a choice. Return to an already-authorized implementation scope
when appropriate; a comparison-only request ends with the usable comparison.

## Browser verification

Use the project browser override and the browser-check procedure. Verification can run
inline or through the available browser-verifier executor. Report actual interaction
coverage and any unverified behavior.
