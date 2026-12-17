# Design

Rebuilt 2026-12-17. The printed board game (2026-10) was drawn for 66 courses; at 350 the page was
43,000px tall. Product truth lives in `PRODUCT.md`. Old version: `git show b47cfce:DESIGN.md`.

## The idea

A skill city. One tower per field, one floor per finished course. Today's course is the orange floor
on the crane, above the field it belongs to. The page reads in order of usefulness: one 15-minute
action, this week, three courses on the desk, three suggestions by mood, proof of finishing, then the
full library and the add box.

## Tokens (locked, from `templates/base.html`)

Paper `#FFFFFF`, plum `#9333EA`, ink `#2A1B3D`, tint `#FAF5FF`, tint2 `#F3E8FF`, hairline `#EAE8F0`,
muted `#6B6480`, peach `#FDBA74`. Peach has one job: the next floor. Poppins for headings and numbers,
Inter for text. Changing any of these needs Phoebe's explicit yes. Never a dark surface.

## 3D cartoon grammar

- 2px ink outlines, flat fills, depth from a solid ink edge under cards and buttons. No blur shadows.
- Buttons press down into their edge. Primary action is plum; one big one per view.
- City: isometric, towers sorted tallest first from the back corner so none hides another.
  Empty fields are dashed plots. Fields are placed by `cityCells` in `templates/index.html`.
- Motion: floors drop in once, the crane floor sways, confetti on a logged step. All of it is off
  under `prefers-reduced-motion`, and the page is complete without it.

## Voice

Short and kind. Say what a small step earns. Never count unfinished courses as a debt.
