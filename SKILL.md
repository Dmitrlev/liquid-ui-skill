---
name: liquid-ui-skill
description: "Use when asked to build «ликвид глаз» (liquid glass): a mockup, component or page in this style from the likvid-ui component kit — containers, buttons, nav, input and form fields."
---

# liquid-ui-skill — mockups by the rules

The skill's job is UI design: input is a screenshot or a description, output is a design mockup built by the rules and fully replacing the previous one. The rules themselves (kit, host, layout) live in `references/`; here is only the workflow and the boundaries.

## Workflow

1. **Intake.** Parse the input: screenshot/description. List the blocks top to bottom (header, navigation, content, footer), the style, the accent color, the interactivity. If the screenshot leaves anything ambiguous — decide in favor of a "live" prototype: tabs and buttons switch, counters work.
2. **Read `references/protocol.md`** — where the files live, how replace-to-the-root works, how not to break the wiring.
3. **Read `references/kit-rules.md`** — kit rules and code style for the mockup.
4. **Read `references/layout.md`, `references/sizes.md`, `references/anatomy.md` and `references/inputs.md`** — layout, metrics, patterns, and the input/form canon.
5. **Build the mockup.** Write `Mockup.css` first (name all styles with a fresh prefix), then `icons.tsx`, then `Mockup.tsx`. Write one file at a time, never rewriting a finished one.
6. **Visual check — mandatory.** Render the real page in a browser (headless chromium is fine), take a screenshot, inspect it against the input, and attach the screenshot path in the report. A DOM check is NOT a substitute for a visual one: the DOM can be perfect while the screen is broken. Procedure and paths: `references/protocol.md`, "Visual verification".

## Iron rules

1. One mockup at a time: before building, the old contents of `src/mockups/` are deleted, no neighboring new file appears.
2. Components — only from `likvid-ui` (in dev it resolves to the lib's `src`, reinstalling is not needed).
3. The mockup's accent is a local `--color-main` override at the mockup root, not an edit of the playground's global tokens. Right next to it in the root there is always the mirror `--likvid-color-main: var(--color-main)`: the lib consumes only `--likvid-*` names.
4. The mockup is responsive: the two-column grid collapses to one at ≤720px.
5. Mockup CSS classes carry a unique prefix (the old one had `gt-`) so they never cross demo sections.
6. Before starting work, the host entry must contain `import 'likvid-ui/theme.css'` — tokens and the `html` background come from there; overrides go in a separate stylesheet imported below theme.css (it sits in an `@layer`, unlayered styles always beat it).
7. Wherever the widget radius is used, `corner-shape: squircle !important;` stands there without exceptions. End of build: the count of `corner-shape` declarations equals the count of widget-radius sites; a mismatch means the mockup is not done.
8. Navigation lists: `NavListPanel` for a navigation stage (rows leave with the transition), `LiquidNavListPanel` for a panel that lives across steps; full rules in `references/kit-rules.md`, "Navigation lists".
9. Inputs: assemble from a wrapper + bare input (no ready-made component); paddings live on the INPUT, never on the wrapper; liquid only in accent spots, regular forms are white; one text per row (placeholder only); every field and every group gets a SHORT caption below (a group — one shared); validation is red text under the row text, aligned with it; dividers are inset on both sides; press scales the shell (a group scales as one card); 2–4 fields per widget group. Full canon: `references/inputs.md`.
10. Every build finishes with a screenshot-based visual check (desktop + mobile widths), the screenshot saved to a known path and attached to the report; "the DOM is fine" is never the answer.

## Structure

```
.
├── SKILL.md
└── references/
    ├── protocol.md   — where files live, how to replace, how not to break TestSection
    ├── kit-rules.md  — the kit + react style for mockups
    ├── layout.md     — block layout: background, widths, order, grids
    ├── sizes.md      — metrics: typography, control sizes
    └── anatomy.md    — screen patterns: liquid vs regular
```
