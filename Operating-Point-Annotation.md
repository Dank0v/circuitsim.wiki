# Operating Point Annotation

After an `.OP` run, press **K** to open the annotation menu — the fastest way to sanity-check a bias point without reading chat output.

## Annotate Operating Points

Floats up to **4 chosen parameters over every device in the world**: node voltages, branch currents, and for transistors the full internal parameter set ngspice reports (an IC MOSFET exposes ~65 parameters — vgs, vds, vdsat, gm, gds, capacitances, …).

## Edit Shown OP

Pick which parameters are displayed, **per device type** — one row per type (all resistors share one "Resistor" row), each with four selectable slots, chosen from a grid of everything ngspice reports for that device class. Selections apply immediately; they are session-only.

## Derived MOSFET figures of merit

Computed automatically and listed right next to `gm` in the parameter picker:

- **gm/id** — inversion-level / efficiency
- **gm/gds** — intrinsic gain
- **fT** = gm/(2π·cgg) — transit frequency

## Sweep frames

Parametric and temperature `.OP` sweeps produce **one annotation frame per swept value** (labelled e.g. `W=2u` or `85C`), with `<` / `>` arrows in the K menu to step through them and watch the bias points move.

## Subcircuit projection

While annotation is active, any [[Subcircuits|Subcircuit]] block with `.OP` data floats a shrunk 3D copy of its inner circuit above itself, with each internal device annotated — the bias of every transistor inside a chip, without unpacking it. Chips converted before mod version 1.5.0 must be re-converted once to carry the required device map.

## Notes

- Monte Carlo `.OP` runs annotate frames only for batches of ≤ 40 runs.
- Annotation replaces the normal floating value labels while active; press K again to manage or turn it off. The plain label toggle stays on **L**.
