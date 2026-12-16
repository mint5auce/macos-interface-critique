# macOS Interface Critique

An agent skill for reviewing **information-rich native Mac interfaces**.
It helps you decide what people need to see together, which controls deserve their attention and what slows them down on the hundredth repetition of a task.

Consider an audio mixer with 24 channels.
Moving the meters into an inspector frees up space, but now the engineer has to select channels one at a time to find the one that’s clipping.
The critique asks what a simpler layout would cost before recommending it.

## Install

**For the full review, install [Impeccable](https://skills.sh/pbakaus/impeccable/impeccable) and [SwiftUI Expert](https://skills.sh/avdlee/swiftui-agent-skill/swiftui-expert-skill) alongside this skill.**
Impeccable guides the workflow review, and SwiftUI Expert helps check the feasibility of changes to SwiftUI apps.
Both are optional.
If either is missing, the agent uses the review guidance in this repository.

Run these commands with the [skills CLI](https://github.com/vercel-labs/skills) and select the same agent for all three skills.
The `--global` flag makes the skills available across projects.

```sh
npx skills add mint5auce/macos-interface-critique --global
npx skills add pbakaus/impeccable --skill impeccable --global
npx skills add AvdLee/SwiftUI-Agent-Skill --skill swiftui-expert-skill --global
```

## Ask for a review

Share a screenshot, mockup, running app or relevant source files.
Describe who uses the interface, what they do repeatedly and what a mistake would cost.
For a resizable window, two screenshots showing the same data and selection at different widths are particularly useful.

### Example prompt for Codex

> Use `$macos-interface-critique` to review these two sizes of our render queue.
> Editors need to compare failed jobs and retry one version for a particular client without disturbing other jobs.
> What would you change first, and what would you keep?

A useful finding might be that the narrower window cuts off the version number at the end of every filename.
Keeping the suffix visible lets editors compare versions without opening each job, while preserving the compact rows they use to scan the queue.

## How it works

1. **First impression** - The agent examines the interface before consulting design guidance.
   It looks at what draws the eye, what appears selected and what the next action seems to be.
2. **Workflow** - The agent applies Impeccable’s *Operate* principles to spot unnecessary decisions, hidden state and repeated steps.
   It considers both first-time discovery and experienced use.
3. **Native Mac behaviour** - The agent checks relevant [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos) for window resizing, command placement, keyboard use and accessibility.
   For SwiftUI apps, it consults SwiftUI Expert to check whether the recommendations fit the implementation.

The agent weighs any disagreements between the three passes and returns one prioritised critique.
It explains the trade-offs, what to preserve and how to test the leading recommendation.
It also flags what the evidence can’t establish, such as whether a keyboard shortcut exists when only a screenshot is available.

**Review only by default.**
Your code stays unchanged.
