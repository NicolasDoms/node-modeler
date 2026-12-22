# node-modeler

A browser-based, node-graph editor and simulator: wire typed nodes
into a model, run it, and watch the plots update reactively.

**Live site: https://nicolasdoms.github.io/node-modeler/**

## What it is

node-modeler is a graphical, node-based modeling tool in the spirit
of Simulink. Drag nodes from a library onto the canvas and wire them
together — the output of one node feeds the input of the next.

- **Reactive simulation** — every edit re-runs the model and
  refreshes the plots, so the graphs always show the current model;
  **Animate** plays the run tick by tick with every node showing its
  live value.
- **Typed connections** — color-coded wires carrying floats,
  booleans or strings, plus yellow structural state-machine links;
  junction and buffer nodes pass any type through.
- **Physical units** — floats can carry a unit, and the math is
  dimension-checked: m ÷ s is m/s, m + s is rejected.
- **Node library** — dynamics (integrator, accumulator, buffer, PID
  controller, ramp limiter, moving average, ...), arithmetic (sum,
  multiply, gain, clamp, ...), logic (compare, select, hysteresis,
  edge detector, SR latch, counter), finite **state machines**
  (state / transition / start, plus a query node), inputs
  (constants, sine / sawtooth / square generators, noise, pulse)
  and **plotting** (time-series plots, histogram, boxplot, XY plot,
  timeline, CSV export).
- **Feedback loops welcome** — as long as they pass through a node
  with memory (integrator, accumulator, buffer, ...).
- **Demo models** — open the Help menu to load a working example.

## This repository

This repository contains only the compiled static app, deployed
from a privately developed source. It is rebuilt and force-pushed
as a single-commit snapshot on every release — the vX.Y.Z tags are
its only per-version history.

**Live site:** https://nicolasdoms.github.io/node-modeler/
**Changelog:** [CHANGELOG.md](CHANGELOG.md) (also tagged per version)
