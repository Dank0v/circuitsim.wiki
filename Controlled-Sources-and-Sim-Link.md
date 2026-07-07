# Controlled Sources and Sim Link

## The four dependent sources

| Block | SPICE device | Function |
|-------|--------------|----------|
| **VCVS** | `E` | voltage-controlled voltage source |
| **VCCS** | `G` | voltage-controlled current source |
| **CCVS** | `H` | current-controlled voltage source |
| **CCCS** | `F` | current-controlled current source |

Each is a 2×3 multi-cell block: one side is the **control** pin pair, the other side is the **output** pin pair. Right-click to set the gain (voltage gain, transconductance, transresistance, or current gain depending on the type).

- **VCVS / VCCS** sense the voltage *across* their control pins (high impedance — the control side draws no current).
- **CCVS / CCCS** sense the current *through* their control side — wire the control pins in series with the branch whose current should steer the output.

## Sim Link Block

The **Sim Link Block** bridges two physically-disconnected sub-circuits into the **same netlist** without unioning their nodes. Both regions are extracted into one simulation, but their nets stay electrically separate.

Typical use: a CCVS/CCCS whose controlling branch lives in a completely different part of the world — link the two regions with Sim Link so the controlled source can reference the remote branch, without running a wire (which would short the two circuits together).
