<!-- claude-projects-attribution: {"github_login":"ALuck0"} -->

## Problems

- It isn't obvious when you're customizing the dashboard. The only signs are a "Done" button and a "Hidden widgets" card.
- "New" sits beside Customize, so it reads as "new widget", but it adds an account.
- Switching between one and two columns is only possible in Settings > Appearance.
- Widgets can be dragged and resized at any time, with controls that only show on hover.

## Changes

- Customizing now has its own bar in place of the page header. It stays in view while you scroll and holds a column switch, "Add widget" (the hidden widgets) and "Done".
- Dragging, resizing and hiding only work while customizing. The controls are always visible there, and the widgets' contents are faded and can't be clicked.
- With two columns, Half/Full is in each widget's header. Height stays behind the sliders button.
- Two columns still need a window of at least 1536px. Narrower windows show the switch disabled with the reason; phones leave it out.
- "Customize" has a visible label, and "New" is now "New account".

**Design system:** nothing in it suited a dark (`bg-inverse`) surface, so this adds `on_inverse` and `outline_on_inverse` to `DS::Button` and `DS::Link`, and `on_inverse`, icons and a disabled look to `DS::SegmentedControl`. The design system guide covers when to use them.

## Validation

- Browser tests pass (695), and rubocop, erb_lint, Biome lint and Brakeman are clean.
- The main suite has 1 failure in 26,073 tests, `Provider::OpenaiTest`'s "Ruby-style" header test. It was run on Ruby 3.3.6 instead of 3.4.13, and the same test fails there on unchanged main.
- The new translations (de, es, fr, id, nb, nl, pt-BR, zh-CN, zh-TW) need a native check.

## Screenshots

| | Before | After |
|---|---|---|
| Dashboard | {{today-view.png}} | {{dashboard.png}} |
| Customizing | {{today-custom.png}} | {{customize-light.png}} |

| Dark theme | Phone |
|---|---|
| {{customize-dark.png}} | {{customize-phone.png}} |

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_015ZfmwKsLXRLA6m2rC9SSh6
