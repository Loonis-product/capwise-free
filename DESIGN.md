# CapWise Free: design

Warm paper white, black buttons and soft photo textures behind frosted glass. Quiet and exact, like a well-kept letter to investors. Color comes from nature: moss, sand, stone, terracotta.

## Color roles

Sections read roles, never colors.

| Role | Value | Use |
|---|---|---|
| `--role-page` | #f8f8f7 | Page background |
| `--role-surface` | #efefeb | Quiet panels, a hovered cell |
| `--role-raised` | #ffffff | Menus, fields, text on black buttons |
| `--role-ink` | #1a1a1a | Headlines, text, main buttons |
| `--role-ink-soft` | #5c5c59 | Longer text |
| `--role-ink-muted` | #6b6b6b | Labels, dates and small notes |
| `--role-line` | #e4e4e2 | Hairlines between cells and columns |
| `--role-on-photo` | #ffffff | Text on dark pictures |
| `--role-accent` | #d9692f | Hovered menu links, keyboard outline |
| `--role-accent-deep` | #b4531f | The button of one hero card, small labels, the main button under the mouse after a recolor |
| `--role-accent-soft` | #f6e6dc | A pale tint of the accent |

The main buttons are black on purpose. `npm run recolor -- "#24508a"` gives them a brand color, together with the accents.

Each strategy has one color for its marks: `--color-venture-gold`, `--color-growth-green`, `--color-credit-blue`, `--color-real-assets-coral`. Use them only for that strategy.

## Type

- Geist, normal weight, for everything. Geist Mono for a few small numbers and labels.
- Headline classes: `heading-style-display` for the first screen, `heading-style-h2` or `section-header_title` for a section, `heading-style-h4` and `heading-style-h6` for cards.
- Text classes: `text-size-large`, `text-size-small`, `text-size-tiny`.
- A long statement can have its second half in a quieter tone: `h1-approach_muted`.
- One `h1` on the page.

## Shape and space

- Content is 1040 px wide: `padding-global`, then `container-default`.
- Lists are tables of hairlines, not cards with shadows. Large panels have 24 px corners, buttons 8 px.
- Most section heads have the headline on the left and one small button on the right: `section-header_component`.
- Buttons: `button` (black), `button is-secondary` (light), with `is-small` in section heads.

## Pictures

- Textures from nature, close up and soft: grass, dunes, linen, stone, silk. No office stock photos.
- A frosted card (`glass-card_component`) can stand on a texture and show two to four short lines.
- Every strategy has a glass sphere with a small object inside.
- Portraits are round, in natural light.

## Writing

- Calm and exact. Say what the firm does, for whom and with how much.
- Headlines up to 9 words, lead texts up to 25.
- Every figure needs a date and a source from the owner. No number is better than an invented one.
- No promises about returns. Keep the legal lines in the footer and below the numbers, in the owner's own wording.
