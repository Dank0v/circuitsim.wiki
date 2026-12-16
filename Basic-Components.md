# Basic Components

All value fields accept SI prefixes (`f` `p` `n` `u`/`µ` `m` `k` `M`/`Meg` `G` `T`), optionally followed by a unit: `4.7kΩ`, `100mV`, `10mA`, `5mH`, `1MHz`, `2us`. The case of the prefix matters: `m` is milli and `M` is mega (in SPICE itself both mean milli; write `Meg` if you want to be sure). Right-click a component to open its edit screen.

## Resistor, Capacitor, Inductor

The three ideal passives. Each has:

- **Value** — resistance / capacitance / inductance, or a Param-block variable name (see [[Param and Commands Blocks]]).
- **Tolerance (%)** — optional. Shown on the floating label (e.g. `1kΩ ±5%`) and used by [[Monte Carlo and Tolerances]]: each Monte Carlo run draws the value from a Gaussian with ±tolerance = 3σ. Outside Monte Carlo the nominal value is always used.

The **Inductor** additionally has an optional **series resistance** field. Existing/new inductors default to ideal (0), but note that an ideal inductor placed directly across an ideal voltage source makes the DC operating point unsolvable ("singular matrix" error) — a small Rser (e.g. 1m) fixes it.

## Voltage source

One block, three drive types selected in its edit screen:

- **DC** — constant voltage.
- **SIN** — sinusoidal source (offset, amplitude, frequency).
- **PULSE** — pulse source (levels, delay, rise/fall, width, period).

An AC magnitude is used for [[Simulate Block and Analyses|AC analysis]] small-signal sweeps.

## Current source

Constant current source. Sign convention (standard SPICE): positive current flows from **+ to − inside the source** (front → back), so a source with its front on a load node *pulls* current out of that node. Rotate the block 180° to reverse the direction.

## Behavioral (arbitrary) sources

Two B-source blocks driven by a free-form ngspice expression:

- **Behavioral voltage source** — emits `B<n> n+ n- V=<expr>`
- **Behavioral current source** — emits `B<n> n+ n- I=<expr>`

The front face is n+, the back is n−. The expression can reference node voltages like `v(in)` — but a net only *has* a name if a **Voltage Probe** with that label sits on it, so place and label a probe on every net your expression references. Example: `V = 5*v(in) + 0.1*v(in)^2`.

## Diode

Basic SPICE diode by default. The edit screen has an optional **model** field: leave it blank for the built-in diode, or enter a model name (e.g. `D1N4148`) defined in one of your libraries (see [[Model Libraries]]). In KiCad/LTspice modes the mod automatically detects whether the library defines the diode as a `.model` card or a `.subckt` macromodel and emits the right SPICE device.

## VC Switch

A voltage-controlled switch (ngspice `S` device with a `SW` model). Configurable **threshold**, **hysteresis**, **on/off resistances**, and an optional **initial state**. Switches with identical parameters share one `.model` line in the netlist.

## Wire and Ground

- **Wire** — connects components. Renders as straight / L / T / cross pieces automatically and is aware of which sides of a component are pins.
- **Ground** — node 0. Every circuit needs at least one; without it ngspice has no 0 V reference and every analysis fails. The pre-run linter warns about this (see [[Troubleshooting]]).

## Probes

- **Voltage Probe** — labels and measures a net. The label becomes the net's name in the netlist (`v(label)`), usable in behavioral expressions, Commands-block lines, and the [[Measurement Builder]]. Options:
  - **Name only** — names/merges the net without plotting or printing it.
  - **Subcircuit pin** (+ pin order number) — marks the net as an external terminal when converting the circuit into a chip; see [[Subcircuits]].
- **Current Probe** — placed in series in a branch; reports the branch current.
