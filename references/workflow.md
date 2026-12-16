# Workflow review

Use Impeccable as a source of design principles for this pass.
If installed, consult its `SKILL.md` for Operate mode, `reference/operate.md` for product guidance and the cognitive load and usability heuristics in `reference/critique.md`.
Use the installed skill catalogue to locate the files.
This is a reading task only.
Skip command execution, web detectors, browser overlays, scoring, saved reports and project setup.
If unavailable, use the review below and be clear about which sources informed the result.

## Trace a real decision

Follow the task from finding the right object through choosing an action, confirming its effect and returning to work.
Compare how a newcomer would discover the action with how a proficient user would repeat it.
For a monitoring tool, include spotting an exception and returning to the overview.
For each point of friction, identify whether it comes from the task itself or the interface.

| Question | Evidence to look for |
| --- | --- |
| What needs to be seen together? | Values compared across rows, a preview and its settings, current and previous state, units and column headers. |
| What competes for attention? | Static chrome louder than changes, routine status styled like a warning, repeated borders or labels obscuring groups, inconsistent type or alignment. |
| What must be remembered? | Hidden filters, ambiguous scope, a selection that disappears when focus changes, values carried mentally between panes. |
| What slows the next cycle? | Repeated disclosures, pointer travel, modal interruptions, lost scroll position, controls that move when data updates. |
| What makes an error expensive? | An unclear target or batch size, weak confirmation of the result, loss of context, missing recovery paths where verified. |

## Test the proposed simplification

Try improving grouping, alignment, wording or emphasis before hiding useful information.
For each proposed move, state what becomes easier and who pays in extra actions, lost comparisons or reduced discoverability.
Count only observable steps and distinguish one-off setup from work repeated per item.
Visible control count alone says little about the number of decisions required.

For example, moving a peak level from each mixer channel into an inspector saves space but turns comparison across channels into a sequence of selections.
Keep the meters aligned and visible if comparison is the point.
An infrequently changed calibration option could move to the inspector with little cost.
