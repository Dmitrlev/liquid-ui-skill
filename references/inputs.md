# Inputs and forms — the canon

> Keywords: input, form, field, placeholder, caption, hint, grouping, value row, grouped shell, weights.
> Mandatory reading for any mockup with form fields.


Top rule: liquid (the glass capsule) is for ACCENT inputs only — a page
search, the single focus field of a screen. A regular form is built as a
regular block: a white surface with the same shape logic as white cards;
glass inside a form is not the default.

## Assembly: wrapper + bare input, no ready-made component

The skill does NOT hand out a ready input component — the variation space
is too large. An input is assembled:

1. Wrapper — `LiquidContainer.label` (glass, pill) for an accent field, or
   a white surface with the same radius logic for a regular form.
2. Inside — a bare native `<input>`: no background, no border, no
   outline; width 100%; font-size 1rem; color inherit.

Liquid wrapper styles: padding `0.875rem 1rem`, `cursor: text`, press
`scale(1.025)` with `0.1s ease-in-out` (the kit press law for inputs).

## Placeholder vs caption

- the field's placeholder answers "what to enter here" — short and to the
  point ("Surname", "E-mail"), the iOS way;
- the caption below only explains "what to provide / why"; it never
  duplicates the placeholder and never stretches into an essay — one
  short line;
- a short placeholder plus a short caption beats long text in both places;
- typographic contrast does the separating: the caption is one step HEAVIER
  than body (weight 500), the placeholder is one step LIGHTER (weight 300)
  and slightly transparent — the two texts never compete.

## Hint caption — iOS pattern (as on the reference photo)

- every hint sits BELOW its field, in gray letters (0.8125rem, muted, weight 500);
- captions never go above the field; nothing is written above it.

## Grouping — rare, just keep it in mind

- semantically close fields may be merged into ONE white shell (or glass,
  when the whole group sits in an accent zone);
- rows inside are ordinary label wrappers separated by inset hairline
  dividers (the iOS grouped-card look);
- a group holds 2–4 fields — no more;
- shape law: ONE field — pill; TWO or more — widget
  (`corner-shape: squircle !important` per the general law);
- the grouped shell carries extra air at its edges: the FIRST row gets extra
  top padding, the LAST row extra bottom padding (the iOS grouped-shell look).

## Value row

A label wrapper may hold not only an input but a row: caption on the left,
value on the right ("birthday → Set") — for pickers, dates and the like.

## One text per row

- inside a row there is ONLY the placeholder ("Surname", "E-mail") — no
  second labels, no bold captions inside the field; one row = one text;
- long "Enter your first name" placeholders are forbidden: only "what to
  enter", one or two words.

## Captions: single field — one below, a group — one shared

- a single field gets at most ONE hint caption under it;
- a grouped shell (2-4 fields) gets EXACTLY ONE common caption under the
  whole shell, explaining the group as a whole;
- rows inside a group carry no captions at all — only their placeholders;
  no captions between rows; nothing above any field.

Well-formed group:

```
[ Surname      ]
[ First name   ]   <-- placeholders only, one inset divider
How it appears in your passport   <-- one shared caption under the shell
```
