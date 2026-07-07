# Transformer and Transmission Line

Both are 2×3 multi-cell two-port blocks: one pin pair on the west side, one on the east side.

## Transformer (coupled inductors)

A pair of coupled inductors (SPICE `K` element) with one primary and one secondary winding. West pins = primary +/−, east pins = secondary +/−.

Edit screen parameters (all sweepable with Param-block variables):

- **k** — coupling factor, 0 < k ≤ 1
- **Lp** — primary inductance
- **Ls** — secondary inductance
- **Series resistance** per winding — defaults to 1 mΩ; set 0 for a fully ideal winding

The turns ratio follows from the inductances: n = √(Ls/Lp).

**Important:** the windings are galvanically isolated. The secondary side needs its **own DC path to ground** (a resistor is enough) or ngspice cannot solve the circuit. The default 1 mΩ winding resistance exists because an ideal winding directly across an ideal voltage source makes the DC operating point unsolvable — setting Rser to 0 in that topology brings the "singular matrix" error back.

## Transmission Line

A two-port line with two modes selected in its edit screen:

### Lossless (SPICE `T` element)

- **Z0** — characteristic impedance
- **TD** — delay, *or* **F** (frequency) with **NL** (normalized length, defaults to 0.25)

If both are given, TD wins. A freshly placed, never-edited line defaults to Z0 = 50 Ω, TD = 10 ns.

### Lossy (SPICE `O` element, LTRA model)

Per-unit-length parameters plus the physical length:

- **R** (Ω/len), **L** (H/len), **G** (S/len), **C** (F/len), **LEN**

ngspice's LTRA model only accepts certain combinations: **RLC**, **RC**, **LC**, or **RG**. Other combinations are rejected by ngspice.

All parameters accept `{param}` expressions for parametric sweeps (see [[Param and Commands Blocks]]).

**Wiring note:** a transmission line is two conductors — each conductor is a DC short from its port-1 pin to its port-2 pin, but the two conductors are separate. Both ports need a DC path to ground like any other circuit node.
