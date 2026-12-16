# Transistors and IC Components

## Discrete transistors

Single-block packaged devices, each with its own edit screen:

- **Discrete NMOS / PMOS** — single-block MOSFETs.
- **Discrete NPN / PNP** — bipolar junction transistors.

Give them a **model name** from one of your libraries (see [[Model Libraries]]), or leave it **empty** for the mod's built-in generic part, which needs no library:

| Block | Built-in model | Behaviour |
|---|---|---|
| NPN / PNP | `CS_GENERIC_NPN` / `CS_GENERIC_PNP` | Gummel-Poon BJT, β ≈ 195 / 157 at 2 mA, V<sub>BE</sub> ≈ 0.67 V, Early voltage 100 V / 60 V |
| NMOS / PMOS | `CS_GENERIC_NMOS` / `CS_GENERIC_PMOS` | 3-pin VDMOS with body diode, threshold ±2 V, K<sub>P</sub> = 0.2 A/V², 60 V; a CMOS inverter made of the pair switches at V<sub>DD</sub>/2 |

With a library, in the `ps`, `ki`, and `lt` compatibility modes the mod scans the included library files and automatically detects whether the name refers to a `.model` card (e.g. an LTspice-style VDMOS power FET) or a `.subckt` macromodel (e.g. KiCad's BJTs) — and emits the correct SPICE instance either way. You don't need to know which kind your library uses.

## IC / PDK components

Multi-block devices intended for IC design with a process design kit:

- **IC Resistor** — 2- and 3-pin resistor with a model name.
- **IC Capacitor** — same idea for capacitors.
- **IC NMOS4 / IC PMOS4** — 4-terminal MOSFETs (drain, gate, source, bulk) with **model name, W, L, multiplier (m), and number of fingers (NF)** fields, plus a mirror toggle in the edit screen.

### PDK selection

The PDK choice (model prefix and MOSFET geometry handling) lives **on each IC component**:

- **`none` / `placeholder`** — emits a bare `W/L/m` instance; W and L are read as SI meters.
- **`sky130A`** — full SkyWater SKY130 geometry via a per-PDK formula table; W and L are read in **microns**, and NF is editable.

The device multiplier is emitted as ngspice's built-in `m=` for all IC devices. W, L, mult, and NF each accept a Param-block variable name for parametric sweeps (see [[Param and Commands Blocks]]).

To point the simulation at the PDK's model files, use the Simulate Block's `.lib`/`.include` paths — see [[Model Libraries]].

## Operating-point inspection

After an `.OP` run, press **K** to float chosen device parameters over every transistor — including derived figures of merit (gm/id, gm/gds, fT) for MOSFETs. See [[Operating Point Annotation]].
