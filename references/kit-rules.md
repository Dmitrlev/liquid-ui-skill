# Kit rules and code style for mockups

## Surfaces: what is liquid and what is not

Components prefixed with `Liquid*` (`LiquidButton`, `LiquidContainer`, `LiquidRadio`, `NavBarBase`) are accents. They stand in meaningful places — actions, selection, navigation, key cards. "Liquid everywhere" means "liquid nowhere": when every surface is glass, none of them stands out.

Surface hierarchy, from plain to accent:
1. **Text blocks and content** — plain `background: #fff`, no shadow, no glass, no border. This is the default for paragraphs and text sections; they are not liquid elements.
2. **Grouping on the background** — widget cards (`LiquidContainer.section`) only when a group must be separated from the white fill.
3. **Actions and selection** — `LiquidButton`, `LiquidRadio`; surgically, every instance with a reason.

### Nested accent: liquid inside liquid is forbidden

You may not put a `LiquidButton` into a glass container — neither the glass nor the accent variant. Glass is a one-level surface: a second layer inside reads as garbage, and the accent is lost twice (you can see it: an accent pill inside a glass shell is junk). The rule is absolute, no exceptions.

An action inside a glass container is always a plain button: ghost (transparent, `currentColor` icon) or solid-accent (`var(--color-main)` fill, no glass). Such buttons differ from the mockup's other buttons in no radius way: pill by default (`border-radius: var(--radius-pull)`).

Gray/secondary/link buttons outside glass shells take the lib's plain component (`GrayButton` from `likvid-ui` — gray fill from the lib token `--likvid-color-gray`, label from `--likvid-color-main`, `href` makes it a link button), never hand-rolled CSS. It is NOT liquid: no glass, no bevel, and it still never goes inside a shell — the nested-accent ban above stays absolute.

### Icon-button group (toolbar)

Scope: everything in this section is about liquid buttons and their grouping — the shell and its buttons are one liquid interaction system. Plain (non-liquid) buttons will get their own rule section as scenarios dictate; until then they follow the general button laws (radii from `layout.md`, touch sizes from `sizes.md`, no invented states).

Combine only buttons that are similar in meaning and equal in role (account/orders/favorites) — via `LiquidContainer` (shape="pill"): the container is the group's glass capsule shell, the user sees one toolbar, several spots are clickable.

A first-class button with its own meaning (search, cart, settings, menu) does not join the shared shell: a separate `LiquidButton` plus a shell for the rest — two liquid elements per row. Primacy is judged by the row, not by the icon: the same cart among four equal counter-actions is secondary and groups alongside them; it is split out only when it alone carries the row's main meaning. The split itself is the accent: the separated button need not be accent-colored, glass suffices. A one-button shell is never built — a lonely button is a `LiquidButton`, not a container.

Separate buttons of one row are still one cluster: they sit close with a small step (gap 8–12px), not scattered to the edges of the header. The cluster is pinned to the edge by layout means (a non-liquid wrapper or `margin-left: auto`), not by a second glass shell.

Inside the shell, `LiquidButton`s are forbidden (the nested-accent rule): real toolbar buttons are plain `<button>` — ghost for regular ones, solid-accent for the main one (submit). The toolbar's accent is a `var(--color-main)` fill, not glass.

Toolbar buttons are buttons like all others: pill radius by default (`var(--radius-pull)`), and the corner law from `layout.md` applies to them without concessions. The toolbar shell is pill too: a row of pills is wrapped into a capsule. Widget shape on a button is only possible when the button itself declares it (`shape="widget"`) — an explicit variant, never the default.

The shell itself is the button. Put the lib's canonical press on the shell class — the same `:active { transform: scale(1.05); filter: brightness(1.2) }` that `liquidButton.module.css` uses (copy the actual values from the installed lib, do not hardcode from memory) — so the whole capsule reacts as one control: the shell scales and brightens, and that is the entire press feedback.

Inner buttons claim the whole shell territory: no gaps or outer paddings leave dead zones — the shell padding stays minimal, padding lives inside each button, and each button's hit area covers its full slice of the shell. A pressed button has no visual of its own: no background, no ring, no own transform or filter — the shell press already shows it, the button itself stays silent.

Uniform rhythm inside the shell: the distance between neighboring buttons equals the distance from an edge button to the shell border — air in the middle must not be wider than at the edges (visually too much space is a bug, not density). Recipe: button horizontal padding `P`; shell `padding-inline: 2P`; first/last button lose the outer padding (`padding-inline-start/end: 0`) — the shell's own `2P` takes its place, so between-icon gap = edge gap = `2P`. Content-sized tracks (`max-content`), not stretched `1fr`: stretching re-widens the middle air as the shell grows. Edge selectors take `:first-of-type`/`:last-of-type`, never `:first-child` — the lib injects its `.shadow` bevel div as the wrapper's first child.

Canonical toolbar scale (Apple reference): icon 32px, button slice min-height 64px, `P = 16` (rhythm = 32px), shell min-height 64, and a standalone round `LiquidButton` of the same 64px scale flanking the shell where the row has primary actions. The compact scale (`P = 8`, icons 18–20, slice 44) is allowed only when the row's content forces it — labels, counters, cramped product headers (Ozon-like). A toolbar in a row of its own lives at the canonical Apple scale, not at the old 2px-gap density.

The lib is the only style source for the shell: from the lib take exactly the press — copy the `:active` block and its `transition` from the current lib button CSS onto the shell class, and add nothing else to styles: no hover states, no rings, no color shifts on shell or buttons. The shell is glass + canonical press, full stop.

Ghost toolbar buttons are transparent at rest: a background inside a glass/white shell is forbidden — a second layer on one surface. A light chip under a button is allowed only above media and gradients (a wishlist heart on a product photo), where the icon would otherwise sink.

### Accent — from the original, submit in accent

The mockup always declares an accent color: if the original (screenshot/description) has one — take it into the mockup root's `--color-main`, do not substitute the playground's default. Right next to it in the root sit the mandatory mirrors for library components: `--likvid-color-main: var(--color-main)`, and when overriding `--radius-widget` also `--likvid-radius-widget: var(--radius-widget)` — the lib reads only `--likvid-*` names, and the bridge at `:root` does not reach into the mockup's scope. Submit/primary buttons are accent (`variant="accent"`): that is where the eye lands first.

This rule is working, not iron: from screenshots we will clarify which other elements pull the accent.

### No liquid on white

A white regular surface is the content base, not a stage for an accent: a liquid element (glass or accent glass) placed on white loses both the glass and the accent — it reads as a foreign stain. Liquid lives on the tinted background (global `#f5f5f5`). So the header/panel hosting a liquid button or a glass toolbar must have no white background of its own; if the surface is white — buttons in it are plain.

Concrete "no liquid here" cases will keep extending this section.

## Install and styles (real project)

```bash
yarn add likvid-ui
```

Import the base tokens once, in the app entry — the order does not matter, the `@layer likvid.tokens` always sits below your unlayered styles:

```js
import 'likvid-ui/theme.css'
```

- **Exports:** `likvid-ui` — `LiquidContainer`, `LiquidButton`, `ButtonLoader`, `GrayButton`, `NavBarBase`, `LiquidRadio`, `NavListPanel`, `LiquidNavListPanel` (the middle two need peer `swiper`); `likvid-ui/theme.css` — kit tokens. The kit is React-only: no next entry, no router coupling.
- **Peer deps:** `react >= 18`, `react-dom >= 18`, `swiper >= 11` (only for `NavBarBase`/`LiquidRadio`).
- **Token bridge:** components consume only `--likvid-*`; `theme.css` derives them from project variables with fallbacks — `--likvid-radius-widget ← --radius-widget (24px)`, `--likvid-radius-pill ← --radius-pull (9999px)`, `--likvid-color-main ← --color-main (#ff0030)` — and sets `--likvid-color-html: #f5f5f5` + the `html` background.
- **Overriding tokens** — in a separate stylesheet imported below the theme import (or a non-layered `:root` block), never by editing `theme.css`: an unlayered rule always beats the layer. A mockup's local accent still needs the root mirror `--likvid-color-main: var(--color-main)` because the theme computes at `:root`, not inside the mockup subtree.
- **Project-provided:** `--likvid-padding-inline-mobile` (bleed insets for `NavBarBase`/`LiquidRadio`; theme does not set it, fallback `1rem`).
- **Publishing pipeline (maintainers):** `yarn build` = tsc + CSS copy into `dist`; `prepack` runs the build, so `yarn pub` ships fresh `dist`; `files: ["dist"]`. Publishing is the owner's job — an agent builds but never publishes.
- In the dev playground this install step does not apply: vite aliases `likvid-ui` to the library `src` (iron rule 2), but the import specifiers (`likvid-ui`, `likvid-ui/theme.css`) stay identical.

## Components from `likvid-ui`

```ts
import { LiquidButton, LiquidContainer } from 'likvid-ui'
import { NavBarBase, LiquidRadio, type I_liquidRadioItem } from 'likvid-ui'
import { NavListPanel, LiquidNavListPanel,
         type I_navListPanelItem,
         type I_liquidNavListPanelItem } from 'likvid-ui'
```

- `LiquidButton` — pill/widget: `shape="pill"|"widget"`, `variant="glass"|"accent"|"accent-dark"`, `isActive`, `disabled`, `isLoading`, `width="100%"`, `callback`. Polymorphic: `as="a"|"div"|...` (`href` is required for `as="a"`). Icon+label go through `children`, not `title`.
- `GrayButton` — the lib's plain (non-liquid) gray/link button: no glass, no bevel; gray fill from the lib token `--likvid-color-gray`, label from `--likvid-color-main`; `href` prop switches it to a link; canonical press built in. For gray/secondary/link actions outside glass shells; never inside one.
- `LiquidContainer` — glass surface with a dot-tag: `LiquidContainer.div`, `.section`, `.button`, `.label`, `.li`, `.a`. Props: `shape`, `className`.
- `LiquidRadio` — segment control: `items: readonly I_liquidRadioItem[]` (`{ value, label, href }`), `value`, `onChange`, `linkComponent?` (router link injection, default `'a'`).
- `NavBarBase` — bottom fixed navbar: `tabs: I_mobileNavTab[]` (`{ title, path, icon, isActive, onPress? }`), plus router-agnostic props `pathname?`, `onNavigate?`, `linkComponent?` (default `'a'`; a router app passes `pathname={usePathname()}` + `onNavigate={router.push}` or its own link component). In a mockup only if it is bottom navigation; never in the page flow.
- `NavListPanel` — regular navigation list (see "Navigation lists" below).
- `LiquidNavListPanel` — liquid navigation panel (see "Navigation lists" below).

### Navigation lists: NavListPanel vs LiquidNavListPanel

Two components cover a group of tappable rows with icon + label (+ optional trailing value). Pick by behavior, not by looks.

- `NavListPanel` (regular) — the rows are a NAVIGATION STAGE: a tap moves to the next screen and the block disappears with it (iOS Settings push pattern). White rounded card, inset hairlines between rows, a chevron on every row, no persistent selection — press/hover tint only.
- `LiquidNavListPanel` (liquid) — the panel LIVES: it stays on screen while the content beside it switches (macOS Settings sidebar, profile menu). Glass shell (`LiquidContainer.section`), no dividers, no chevrons; the row matched by `selectedKey` is highlighted with the accent widget tile (squircle), and a click reports through `onSelect`.

Rules:
1. Never swap roles: a disappearing route list → `NavListPanel`; a panel that remains across steps → `LiquidNavListPanel`. One-off transitions never get the liquid panel; a permanent selector never gets the plain list.
2. Link-first: every item has a REQUIRED `href`; rows render an anchor by default. In a router project pass `linkComponent` (an adapter to react-router `NavLink`, next `Link`, etc.) — never fork the components for routing.
3. Liquid budget: at most one `LiquidNavListPanel` per screen area; it is an accent element, not the default list.
4. Liquid selection is controlled: `selectedKey`/`onSelect` come from the page (route or state); the component never owns the selection.
5. Dividers and chevrons belong to the regular variant only; the liquid panel stays clean inside the glass.
6. Hover/active feedback follows the input device (`@media (hover: hover)` / `@media (hover: none)`), never the viewport width.
7. Metrics: icons drawn at 1.25rem inside a 1.5rem box, row labels and trailing text 1rem (lib typography); real controls keep ≥44px touch targets.
8. The widget-radius law applies to the card, the rows and the glass shell: `--likvid-radius-widget` always comes with `corner-shape: squircle !important`.

### Inputs: liquid only in accent spots

Top rule: liquid (the glass capsule) is for ACCENT inputs only — a page
search, the single focus field of a screen. A regular form is built as a
regular block: a white surface with the same shape logic as white cards;
glass inside a form is not the default.

#### Assembly: wrapper + bare input, no ready-made component

The skill does NOT hand out a ready input component — the variation space
is too large. An input is assembled:

1. Wrapper — `LiquidContainer.label` (glass, pill) for an accent field, or
   a white surface with the same radius logic for a regular form.
2. Inside — a bare native `<input>`: no background, no border, no
   outline; width 100%; font-size 1rem; color inherit.

Liquid wrapper styles: padding `0.875rem 1rem`, `cursor: text`, press
`scale(1.025)` with `0.1s ease-in-out` (the kit press law for inputs).

#### Placeholder vs caption

- the field's placeholder answers "what to enter here" — short and to the
  point ("Surname", "E-mail"), the iOS way;
- the caption below only explains "what to provide / why"; it never
  duplicates the placeholder and never stretches into an essay — one
  short line;
- a short placeholder plus a short caption beats long text in both places;
- typographic contrast does the separating: the caption is one step HEAVIER
  than body (weight 500), the placeholder is one step LIGHTER (weight 300)
  and slightly transparent — the two texts never compete.

#### Hint caption — iOS pattern (as on the reference photo)

- every hint sits BELOW its field, in gray letters (0.8125rem, muted, weight 500);
- captions never go above the field; nothing is written above it.

#### Grouping — rare, just keep it in mind

- semantically close fields may be merged into ONE white shell (or glass,
  when the whole group sits in an accent zone);
- rows inside are ordinary label wrappers separated by inset hairline
  dividers (the iOS grouped-card look);
- a group holds 2–4 fields — no more;
- shape law: ONE field — pill; TWO or more — widget
  (`corner-shape: squircle !important` per the general law);
- the grouped shell carries extra air at its edges: the FIRST row gets extra
  top padding, the LAST row extra bottom padding (the iOS grouped-shell look).

#### Value row

A label wrapper may hold not only an input but a row: caption on the left,
value on the right ("birthday → Set") — for pickers, dates and the like.

## Kit CSS rules (full contract — `/workspace/.zcode/skills/likvid-glaz/references/`)

- Background `#f5f5f5` is fixed and dark mode does not cancel it.
- Glass carries no `border`: `rgba(250,250,250,0.75)` + `backdrop-filter: blur(2px)` + `::before` with the inner white bevel (`inset 1px 1px 1px 0 white, inset -1px -1px 1px 0 white`) + soft shadow `0 0 20px -5px #5353531f`.
- Presses: `transition: 0.1s ease-in-out`, `:active { transform: scale(1.05); filter: brightness(1.2) }` — the filter is part of the canonical press: it reads on filled (accent) surfaces too, where `backdrop-filter` is dead behind an opaque background.
- Radii: `--radius-pull: 9999px` (pill), `--radius-widget` (widget, squircle with an `@supports` stub) — every widget-radius site requires `corner-shape: squircle !important;` (the law from `layout.md`); end of build: the count of declarations equals the count of usage sites, a mismatch means the mockup is not done.
- Page paddings: `--site-horizontal-padding` / `-mobile` are host-side; the lib's bleed insets read `--likvid-padding-inline-mobile` (fallback 1rem), the project sets the value.
- Kit styles wiring: the lib's token base is imported once — `@import 'likvid-ui/theme.css'` in global styles; its `@layer` sits below any unlayered host styles, so import order does not matter. Token overrides live in a separate stylesheet below the theme import — not edits to theme.css, not inline in components.

## React style (from the `code-style` skill)

- **One truth for content:** a component accepts exactly one content channel — `children`. No `title`-prop / fallback expressions (`title ? … : children`): writing the label through two channels is a bug by definition, and consumers end up specifying the text twice. (New lib components obey this from day one; the legacy `title` channel inside `LiquidButton` is its historical quirk, not a pattern to copy.)
- **Universal tag, single render:** a component whose tag varies (`button`/`a`/…) renders through ONE `createElement(tag, …)` call — tag is data, the props object is assembled once, no duplicated JSX branches with repeated `className`/`onClick`/`ref`. This is the `LiquidButton` house pattern; duplicated branch JSX is the second-channel sin again.
- **Button identity:** all lib buttons share the SAME disabled wiring — `disabled: tag === 'button' ? disabled : undefined` and `'aria-disabled': disabled && tag !== 'a' ? true : undefined` (native attr where it exists, aria mirror otherwise, both keyed off the tag). Consistency across buttons outranks local a11y micro-tweaks; if the aria line is ever fixed, every button changes in the same commit.
- Functional components only; `interface` for props; named exports; `memo` on the root `Mockup`.
- `useCallback` — for callbacks that flow into memoized children (`LiquidButton` is memoized!): inline arrows in `callback` break its `memo`. List pattern: a `Map` of stable callbacks in `useMemo`.
- `key` — a stable id, never an index.
- `any`/`as unknown as` are forbidden; `JSX.Element` for icons is fine.
- Icons: `() => JSX.Element` with `stroke="currentColor"` — the color inherits from the button.

## Responsive

- Two-column grids — `grid-template-columns: 1fr 1fr` + `@media (max-width: 720px) { 1fr }`.
- Pill rows — `flex-wrap: wrap`.
- Headers and panels must not fall apart at 320px.
