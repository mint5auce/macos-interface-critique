# Native Mac review

Check the relevant parts of Apple’s [Designing for macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos) and the topic links below.
Use the macOS sections and account for the app’s supported OS versions.
If a page needs JavaScript, follow Apple’s “View Markdown” link.
Verify specific claims before attributing them to Apple and link the relevant guidance beside any recommendation that depends on it.
If unavailable, identify the limitation and offer a qualified design judgement.
Treat platform conventions as evidence to weigh alongside the product’s established workflows.

## Choose the checks that could change the verdict

- **Window and workspace.** In [windows](https://developer.apple.com/design/human-interface-guidelines/windows) and [split views](https://developer.apple.com/design/human-interface-guidelines/split-views), check which content yields space first and what remains usable when tiled or resized.
  Look for lost context, clipped identifiers, toolbar overflow and controls that change position under the pointer.
  Distinguish the active document, focused pane and selected object.
- **Selection and comparison.** Check whether [sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars), [tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables) and [inspectors](https://developer.apple.com/design/human-interface-guidelines/panels) agree about the target.
  Where relevant compare no selection, a single selection and a mixed selection.
  Can someone tell which properties are shared, which differ and which items an edit affects?
  Check whether sorting, filtering or live updates displace the item being tracked.
- **Commands.** Compare the [menu bar](https://developer.apple.com/design/human-interface-guidelines/the-menu-bar), [toolbar](https://developer.apple.com/design/human-interface-guidelines/toolbars), [context menus](https://developer.apple.com/design/human-interface-guidelines/context-menus) and inline controls for the same action.
  Check naming, availability, scope and feedback.
  A menu item can teach a shortcut while a toolbar button saves travel.
  Challenge duplicates that compete without serving different uses.
- **Keyboard and accessibility.** Trace a common task with the [keyboard](https://developer.apple.com/design/human-interface-guidelines/keyboards) and the pointer where possible.
  Check focus visibility and return, tab order, standard shortcuts, escape routes and recovery.
  For [accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility), look for colour-only meaning, weak selection contrast and unlabelled controls.
  Verify accessibility names, roles, values and reading order through appropriate evidence before claiming a VoiceOver defect.
  Account for display scale and user settings before inferring sizes or behaviour.

## Ground implementation advice

For SwiftUI, consult the installed `swiftui-expert-skill/SKILL.md` topic router and read only the references relevant to a finding.
Look under `references/` for `macos-scenes.md` and `macos-window-styling.md` for windows, `sheet-navigation-patterns.md` for inspectors, `toolbar-patterns.md` for commands, and `focus-patterns.md` or `accessibility-patterns.md` for interaction.
Use them to check feasibility and version constraints.
For AppKit, unknown frameworks or unavailable skills, keep recommendations at the behaviour level unless the implementation can be verified.
Avoid importing iPhone touch sizes, mobile navigation assumptions or unrelated code refactors.
