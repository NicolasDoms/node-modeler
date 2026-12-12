# Changelog

One section per released version, newest first. Entries are
**minimal**: a user reads and understands what changed in under a
minute — short plain-language bullets, no sub-clauses. Scheme:
**x.y.z** (pre-1.0: `0.x.y`), always written with all three
numbers.

This file ships to the public repository as `CHANGELOG.md` when a
version is deployed (the protocol lives in the source repo's
AGENTS.md). Keep entries link-free plain markdown — headings,
`-` bullets and paragraphs (this renders on GitHub, not through a
custom renderer).

## v0.1.2 — 2026-12-12

- The changelog now lives on GitHub: the version label at the top
  right links to the repository's releases page.

## v0.1.1 — 2026-12-12

- Changelog bullets written across several lines no longer break
  out of the list — the tail text used to start at the far left.
- The bullet indent now scales with your text size.

## v0.1.0 — 2026-12-12

- New **Attach Units** / **Strip Units** nodes: give a signal a
  physical unit (m, kg, s, …) and take it off again.
- Combining nodes check units — meters + seconds is rejected with a
  clear message instead of a nonsense result.
- Unit-carrying wires are **violet**; the unit shows in plots (y-axis
  and legend), tooltips, CSV headers and live readouts.
- New **Physical** category in the toolbox (time-step, attach units,
  strip units).
- The app version now shows top-right; click it to read this
  changelog.
