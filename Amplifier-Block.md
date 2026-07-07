# Amplifier Block

A 5×5 multi-cell op-amp block that instantiates an op-amp **subcircuit model from your libraries** (see [[Model Libraries]]).

## Variants and orientation

The edit screen offers:

- **5-pin variant** — IN+, IN−, VCC, VEE, OUT
- **7-pin variant** — adds the offset-null pins
- **Vertical mirror toggle** — swaps the inverting/non-inverting inputs and the supply rails, so you can wire feedback on whichever side is convenient

## Model

The edit screen's **Subcircuit model** field names the op-amp `.subckt` to instantiate; the model definition itself must come from a library configured in the Simulate Block (`.lib`/`.include` paths, compatibility mode). The **Netlist index** field can pin the instance number (`X<n>`) or be left on `auto`.

The block's pin order matches the industry-standard 5-pin op-amp convention **IN+ IN− VCC VEE OUT** — the same order KiCad's simulation op-amps use, so KiCad and most vendor SPICE macromodels drop in directly. Under LTspice mode, plaintext vendor models such as the **AD8541** are verified to work; see [[Model Libraries]] for which LTspice models can and cannot run outside LTspice.
