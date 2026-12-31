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

## *unreleased*

## v0.15.0 — 2026-12-31

- **App icon** — the app now has a favicon (a node-modeler icon in
  the browser tab and bookmarks).
- **Spectrum hover tooltips** — in the large graphs view, hovering
  over the spectrum's curve shows the exact frequency and value
  (dB in the magnitude panel, degrees in the phase panel). Handy on
  the logarithmic axis, where reading values by eye is hard.
- **Spectrum plot** — new `spectrum` plot node: wire any signal in
  and see its frequency components as a Bode-style plot — magnitude
  in dB and phase in degrees over a log frequency axis. Resolution
  grows with the run length; the frequency unit follows the model's
  time unit. The low end of the axis (fewer than 3 cycles in the
  window) is shaded: those bins are resolution-poor, and the shade
  says so.

## v0.14.1 — 2026-12-27

- **Vector wires: solid trim** — the vector wire's casing is now a
  solid (no longer dashed), slightly thinner line around the teal
  conductor, in the same monochrome tone as before.

## v0.14.0 — 2026-12-27

- **Vectors (2D and 3D)** — new vector data types and a Vectors
  toolbox shelf: assemble/decompose build a vector from its
  component floats and split it back (the portal between float
  math and vector signals), plus dot product, magnitude,
  normalize and the 3D cross product. The math nodes adapt to the
  wire: wire 2D vectors or 3D vectors, the same dot/magnitude/
  normalize handles both (a 2D and a 3D input on one dot is
  refused). A vector travels on one wire — drawn as a teal
  conductor wearing a dashed green harness, with a 2D/3D label;
  the two dimensions are separate types, so a 2D wire never
  silently feeds a 3D input. Vector signals carry no unit in this
  first cut.
- **Vectors ride the everyday nodes** — select, toggle, sum,
  subtract, gain and mix accept vector wires: switch, fold,
  offset, scale and crossfade vectors directly, no per-component
  detour through decompose. All inputs on one node must agree —
  all floats, or all vectors of the same dimension (a scalar
  cannot silently join vectors; mix's factor stays a plain
  number). An unconnected input reads as the zero vector, so
  unused ports stay harmless.

## v0.13.6 — 2026-12-26

- **Units** — the attach-units node now accepts the simulation
  time names (ms, s, min, h, d, mo, y) as real time: a constant
  can say "1 h" in a model that runs in hours and combine with
  the model's own time signals. Previously "h" was refused
  outright while "s" was accepted but could not combine outside
  a seconds-model. The unit field now suggests the model's time
  unit, and a typed time name that doesn't match it gets a hint
  that it won't combine.

## v0.13.5 — 2026-12-22

- **New demo** — "Job worker system" joins the Help menu: a job
  generator feeds a worker — two state machines coordinate, a
  workload inventory fills and drains, cooldown timers pace the
  cycle, and the results land on plots and a timeline.

## v0.13.4 — 2026-12-22

- **State machines** — wires into a transition marker's guard input
  (the port on top of the yellow square) now connect from above,
  matching the port's position, instead of curving in from the
  side.

## v0.13.3 — 2026-12-22

- **State machines** — dragging a wire from one state's output onto
  another state's input now drops a transition node in between and
  wires up both sides automatically (a direct state-to-state wire
  was always refused). The transition lands halfway along your
  drag, its guard input stays unconnected, and one undo removes
  the whole insertion.

## v0.13.2 — 2026-12-22

- **State machines** — transition nodes now render as a small yellow
  square marker with a "next track" icon, in the same style as the
  start node's dot: the guard input sits on top, the state inputs
  and output left and right, and the node's name below the square.
- **State machines** — the start node's blue selection ring shows
  again when the dot is selected (its yellow border had been hiding
  it).

## v0.13.1 — 2026-12-22

- **Timeline plots** — the lane bands are much taller and the card
  hugs its content instead of stretching with empty space; lane
  labels no longer clip out of frame (a wider label column, wrapping
  onto several lines when needed).
- **Timeline legends** — every lane carries its own legend directly
  under it (a boolean lane shows true/false, a string lane its
  states), instead of one mixed legend at the bottom of the card. The
  state names printed inside the colored segments are dark now, so
  they read on the bright fills.

## v0.13.0 — 2026-12-21

- **Timer node** — a new Dynamics-shelf stopwatch: the output counts
  up in simulated time from the last reset (or the start); wire a
  boolean signal to its `reset` input to zero it — held reset keeps
  it at zero. In a state machine, a state's `active` → not → reset
  gives "time since entering the state".
- **Snap to grid** — hold Ctrl while dragging a node and its center
  snaps to a rectangular grid; the grid's dots are visible while the
  key is held. A small "snap / ctrl" key hint in the canvas's
  lower-left corner fills while the key is down. Holding Ctrl while
  resizing a frame snaps the corner being dragged, and so does
  dropping a node from the library.
- **Frames** — frames can be resized from the top-left corner as
  well as the bottom-right, and the header band's corners are
  rounded to match the frame's outline.

## v0.12.1 — 2026-12-20

- **Version label & repo page** — the top-right version button now
  opens the project's GitHub page (was the tags list), and that
  page's README is a proper introduction to the app instead of a
  bare deployed-build note.

## v0.12.0 — 2026-12-20

- **Query machine** — a new State-shelf node that probes a state
  machine from a distance: pick a machine from the dropdown, and the
  node outputs its current state's name as a string plus one boolean
  per state (true while that state is current) — the same values as
  the state nodes' `active` outputs, without wiring across the canvas.
  Its ports follow the machine: adding, renaming or removing states
  updates them (and heals the wires) automatically.
- **Strings** — a fourth data type: text signals on violet wires. A
  **String** node outputs fixed text; strings can be compared for
  equality, passed through junctions and buffers, switched by
  select/toggle, and shown on the new timeline.
- **Compare handles strings and booleans** — its equal/not-equal
  operations compare two strings exactly; booleans keep the full
  operation set. Both inputs must carry the same type.
- **Select and toggle are type-agnostic** — they switch two floats,
  two booleans or two strings; the output follows the inputs' type.
- **Timeline** (replaces the digital plot) — one lane per input,
  drawn as colored segments over time. Boolean lanes keep the
  true/false blocks; string lanes draw one labeled segment per
  value with an automatic color palette. Boolean and string lanes
  can sit side by side in one card.
- **New demo** — "Motor state machine" joins "Signal smoothing" in
  the Help menu: a state machine drives a motor through a repeating
  speed cycle (accelerate, coast, brake, stop) with drag physics,
  probed from a distance and shown live on a timeline.

## v0.11.0 — 2026-12-19

- **State machines** — a third data type and a new **State** toolbox
  group: build finite state machines from **state** nodes (named,
  one output port per outgoing transition — port order is firing
  priority — plus a boolean *active* output and a single `in` port
  taking all incoming transition wires), **transition** guards
  (state in, boolean condition in, state out) and a **start** node
  marking the entry state. Guards fire same-tick; the new state is
  visible one tick later. The *active* output feeds plots and logic
  like any boolean. Machines are named by their start node (m1, m2,
  …) and every state wire carries the machine's name as a label —
  wiring two machines together merges them and relabels their wires.
- **Node coloring simplified** — fully colored nodes are now the
  only look; the *Header only / Fully colored* setting and its
  Settings-menu entry are gone (a previously saved choice is
  ignored). Dark mode is unaffected.

## v0.10.0 — 2026-12-19

- **Fixed — hotkeys no longer fire while typing in a field**:
  Backspace in a comment card's note deleted the card — keyboard
  shortcuts now stay silent inside any text field. Backspace no
  longer deletes the selection at all; use Delete.
- **New — Help menu with demo files**: a Help menu in the menu bar
  with a Demo files section — example models to load and explore,
  one click each (asks before discarding unsaved work).
- **New — comment cards**: free-text post-it notes on the canvas.
  Drag the `comment` item from the library, select the card and write
  your note in the properties panel. Drag to move, resize via the
  bottom-right corner, saved with the model. Text that doesn't fit is
  clipped with a fade hint — resize to see it all. A card inside a
  frame moves with the frame.
- The library's **Routing** category is renamed **Helpers** (it also
  carries the frame and the new comment card).

## v0.9.0 — 2026-12-16

- **New — random boolean source node**: a fresh biased coin flip
  every tick — true with probability P(true) (default 0.5, a fair
  coin; 0 and 1 give constant false/true). The logic-testing
  counterpart of the waveform generators: an irregular boolean
  stimulus for digital plots, logic, counters and boolean
  histograms.
- **New — multi-input histogram**: the histogram accepts several
  inputs — one row per input in the same graph, on one shared
  x-axis so the distributions compare directly. Every input must
  share one unit; each row keeps its own count scale. Float and
  boolean inputs cannot mix on one node (two nodes cover that).

## v0.8.0 — 2026-12-16

- **New — sim-time source node**: the elapsed simulation time since
  t = 0 (tick × time step) as a wire — the running time axis every
  plot shows, now composable like any signal. Carries the model's
  time unit (violet quantity wire). Lives in the Physical category
  next to the time-step source.
- **New — moving average node**: the mean over the last N samples —
  a low-pass filter that smooths noise and ripple, at the price of a
  small group delay. The window is a duration in simulated time (it
  keeps its meaning when the time step changes), and before the
  window has filled, missing samples are read as the input's t = 0
  value, so a constant signal passes through unchanged. The output
  keeps the input's unit. Lives in the Dynamics category.

## v0.7.1 — 2026-12-15

- **New — wire-drop feedback**: when a connection is refused
  (incompatible units, or a feedback loop with no delay in it), a
  short warning now appears at the bottom of the screen for a few
  seconds. The wire used to just snap back silently.
- **Changed — XY plot: points are no longer connected by
  default**. New XY plots start as pure scatter; the "Connect
  points with a line" checkbox turns the line on as before.
- **New — XY plot: same X and Y scale**: a checkbox that uses one
  shared range with equal pixels-per-unit on both axes, so shapes
  keep their true proportions — a 45° line stays 45°, circles
  stay circles. Off by default; each axis auto-ranges
  independently as before.
- **New — XY plot density rendering**: two settings on the XY plot
  for dense scatters: **point size** (the dot diameter as a % of
  the plot width, so the card and the focused view read equally)
  and **point alpha** (a slider from fully transparent to fully
  opaque, blending overlapping points into a visible density
  cloud instead of a solid blob). Both affect the points only;
  a connecting line stays fully opaque.

## v0.7.0 — 2026-12-15

- **New — inventory node**: a bounded accumulator — a stock with
  hard limits (`flow` in, `stock` out). The flow it cannot apply
  is reported split into surplus (inflow that didn't fit) and
  deficit (unmet drain). Bounds are optional: leave min or max
  empty for no limit on that side. One node replaces the whole
  clamping arrangement.
- **Improved — plot series labels**: when a plotted node has
  several outputs (e.g. an inventory's stock, surplus and
  deficit), each series now names its output port
  (`inventory · stock`) instead of all reading identically.
  Single-output nodes are unchanged.
- **Fixed — unit checks on unconnected inputs**: an unconnected
  input's default value is now read in the unit of the signal(s)
  on the node's other inputs. A compare threshold pinned to 5
  against a meters signal now means 5 m instead of erroring.
  Previously any non-zero default on an unconnected input was
  treated as a unitless number and rejected.
- **Changed — PID node ports renamed**: the input is now `error`
  and the output `control` — the names now say what to wire where.
  Saved models using the old `in`/`out` port names must be re-wired.

## v0.6.0 — 2026-12-14

- **New — PID controller node**: out = kp·e + ki·∫e dt + kd·de/dt —
  feed it the error (setpoint − measurement) and tune three gains.
  Step-invariant over simulated time, the derivative sign cannot
  be mis-wired, and the integral term is exposed as a second
  output port you can plot while tuning.
- **Fixed — feedback loops**: a loop through a buffer or accumulator
  now delays the signal by exactly one tick, as intended. Previously
  such loops effectively delayed two ticks — a counter built from a
  sum and a buffer counted in sample/hold steps (1, 1, 2, 2, …)
  instead of cleanly (1, 2, 3, …). Nodes reading a buffer's or
  accumulator's output now see its current value one tick earlier.

## v0.5.0 — 2026-12-13

- **New — power node**: out = in1 ^ in2 with the exponent wired as a
  signal — 2 squares, 0.5 is the square root, −1 the reciprocal.
  Unusable results (negative base with a fractional exponent,
  overflow) output 0.
- **New — boxplot node**: one box-and-whisker per input, side by
  side on a shared y axis — compare several signal distributions
  (median, quartiles, Tukey whiskers, outlier dots). Multiple
  inputs like a plot node; separate nodes for separate scales.
- **Fixed — selected nodes**: a selected node keeps its blue
  outline in every theme and node-color mode (the "full" node
  colors previously painted it over).
- **Fixed — plots**: every recorded sample is drawn again. The XY
  plot and the time-series plots stopped drawing their dots beyond
  200 samples, which left an unconnected XY plot completely blank
  on longer runs.

## v0.4.0 — 2026-12-13

- **New — integrator node**: true ∫u dt over simulated time —
  velocity to position, rate to total. The differentiator's exact
  inverse; m/s in → m out automatically.
- **New — unit names on wires**: a quantity wire shows its unit
  (m, EUR, m·s) as a small label right on the wire.
- **New — dynamic sum and multiply**: both fold any number of
  input ports (two by default, more via the properties panel or the
  new ⊕ button). Unconnected inputs are no-ops — sum adds 0,
  multiply multiplies by 1.
- **New — canvas ⊕ button**: every node that accepts more inputs
  carries a small ⊕ on its bottom edge that adds an input port
  in place.
- **Changed — toolbox regrouping**: the former State group is now
  **Dynamics** — accumulator, buffer, differentiator, integrator,
  ramp limiter, the time-domain family.
- **Changed — min and max merged** into one **min-max** node; the
  mode option picks the side.
- **Breaking**: saved models using the old `min` / `max` node types
  no longer load — use min-max instead. Also, an unconnected
  multiply input now multiplies by 1 instead of zeroing the output.

## v0.3.1 — 2026-12-12

- **Fixed**: feedback loops through the accumulator no longer fail
  to connect when the loop carries a unit — the dimensional check
  falsely saw a unit mismatch where there was none.
- **New**: the simulation time unit dropdown now offers months
  (`mo`) and years (`y`) alongside ms, s, min, h and d. A month
  counts as 30 days and a year as 365 days.

## v0.3.0 — 2026-12-12

- **Rename**: the *integrator* node is now the **accumulator** — it
  adds up its inputs per tick, it does not integrate over simulated
  time, and the old name promised that. Models saved with the old
  node name will not load. A true integrate-over-time node is
  planned under the old name.
- **Self-healing wires**: an edit that invalidates existing wires
  (deleting an upstream wire, changing an attached unit) now
  automatically drops the conflicting wires instead of leaving the
  model in an error state. The first connected input decides what
  stays; one undo restores your edit and the automatic fix
  together.
- Unit-mismatch errors are readable when one side carries no unit
  ("cannot combine m with a unitless signal"), and the full
  message appears on hover over the status bar.

## v0.2.0 — 2026-12-12

- **Custom units**: the Attach Units node now accepts any unit name
  you type — cars, €, people — not just the SI bases. Each name
  becomes its own dimension: cars ÷ s reads as cars/s, and
  cars + people is rejected just like meters + seconds. The
  unit picker suggests the SI bases plus the names your model
  already uses.
- **New look for unit-carrying wires**: a unit wire is now a teal
  wire wearing a dashed orange jacket (the sockets show a teal
  center with an orange border). In dark mode, wires glow softly in
  their own color and unit wires glow orange. Selecting a wire
  turns every part of it blue.
- **Plot improvements**: the y-axis unit is now a rotated title to
  the left of the axis instead of text inside the plot; the XY
  chart follows.
- **Clearer sockets**: once one input of a plot, sum, compare or
  other combining node carries a unit, its other (unconnected)
  inputs show the unit color they now require.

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
