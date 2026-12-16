---
name: macos-interface-critique
description: >-
  Critique the visual design and usability of a native macOS app, window or workflow from screenshots, a running app, mockups or source.
  Use for Mac interface reviews, especially busy professional tools, crowded toolbars, inspectors, tables and keyboard-heavy workflows.
  Skip for iOS-only screens, websites, implementation requests without a review, and general Swift code review.
---

# macOS Interface Critique

Give a candid, prioritised judgement about how well the interface supports the work.
Review only by default.
Leave the project, app data and settings alone, and deliver the critique in chat unless the user requests another format.

## Establish the evidence

Identify the target, the user and a representative task from the brief and available evidence.
For repeated work, identify what a successful cycle looks like and how someone begins the next one.
State consequential assumptions and ask only if missing information would change the verdict.
If no target is identifiable, ask for a screenshot, window or project.

- **Screenshots or mockups** support claims about the depicted state.
  Missing menus, shortcuts, hover behaviour, resizing and assistive technology support are unknown unless shown or independently verified.
  Keep screenshot-only requests within that boundary.
- **Running app** reviews should use the actual Mac interface and representative non-sensitive data.
  When safe and relevant, compare the same content and selection at normal and narrow window widths.
  Vary selection or focus separately to check what changes.
  Use reversible interactions and restore the starting view.
  Avoid live operations that change user data.
- **Source** can establish behaviour and constraints.
  Prefer a current native render when practical and within scope.
  If only code is available, review the interaction model and likely layout risks, mark visual judgements as unverified, and cite files and lines.

## Three passes

Keep each assessment separate until synthesis.
Work from the original evidence each time.
When using independent reviewers, give each the same brief and evidence without the other verdicts.
Otherwise complete each pass in order before opening the next reference.

1. **First impression.** Before consulting design skills, guidelines, prior critiques or implementation rationale, inspect the whole window at its intended size when available.
   Describe what draws attention first, what appears selected, what someone would do next, and what they must keep in view.
   Note one thing worth protecting and the most consequential friction, if any.
   Preserve this initial assessment for comparison.
2. **Task and cognitive load.** Read [the workflow review](references/workflow.md) and apply Impeccable’s Operate principles to the task.
3. **Native Mac experience.** Read [the macOS review](references/macos.md) and check the relevant Apple guidance, using SwiftUI Expert where applicable.

## Resolve disagreements and report

Lead with the verdict and the most valuable change, or explain why the current design should stand.
Give one integrated review.
Merge symptoms with a common cause and flag significant disagreements between passes.
Resolve them using task evidence, accessibility, the cost of mistakes and the cost of repeated work.
When the answer depends on unknown usage, give the deciding observation or a small test.

- **Rank findings** by consequence, frequency and ease of recovery.
  Locate each finding in a specific control, state or step, describe the evidence and user impact, then recommend the smallest effective change and name its trade-off.
  Give the leading recommendation a concrete way to check whether it helps.
- **Say what to preserve** and which task would suffer if it changed.
  Separate optional aesthetic preferences from usability findings.
- **State the limits** of the review briefly, including material assumptions and any critical behaviour left untested.
  Distinguish observations, plausible risks and verified platform guidance.

Scale the answer to the request.
Avoid scores, issue quotas and generic checklists unless requested.
