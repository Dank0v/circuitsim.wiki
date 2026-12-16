# Getting Started

## Your first circuit

1. Open the **Circuit Simulator** creative tab — every block of the mod lives there.
2. Place component blocks and connect them with **Wire** blocks. Wires automatically render as straight / L / T / cross pieces depending on their neighbours, and they know which sides of a component are pins.
3. Every circuit needs at least one **Ground** block — ngspice requires a 0 V reference node.
4. Right-click any component to open its configuration GUI. Value fields accept SI suffixes, with or without a unit: `1k`, `2.2Meg`, `100n`, `10u`, `5p`, `4.7kΩ`, `100mV`, …
5. Place a **Simulate Block** anywhere connected to the circuit (it attaches to wires like any component).
6. Right-click the Simulate Block, choose an analysis, and press **Simulate**. `.OP` results are printed to chat; AC/DC/TRAN sweeps open in the [[Graph Screen]].

Component values and names float above each block in-world. Toggle these labels with the **L** key.

## Probes

- **Voltage Probe** — place it adjacent to a wire node and right-click to give it a label. The simulation reports the voltage of that net under the label's name. Probe labels are also how nets get *names* in the netlist, which matters for behavioral sources and Commands-block expressions (see [[Param and Commands Blocks]]).
  - **"Name only" checkbox** — names and merges the net without plotting/printing it, useful for naming nodes you don't want cluttering the output.
  - **"Subcircuit pin" checkbox** — marks the net as an external terminal when converting a circuit into a chip; see [[Subcircuits]].
- **Current Probe** — place it **in series** (between two wires) to measure the current through that branch.

## Where results appear

- `.OP` operating points go to chat, and can be floated over the blocks themselves — press **K** after a run; see [[Operating Point Annotation]].
- Sweeps and waveforms open in the [[Graph Screen]] (a chat link appears after the run).
- The generated netlist itself can be inspected with the Simulate Block's **View Netlist** button.

## Suggested next steps

- Explore the [[Example World]] to see working circuits of increasing complexity.
- Read [[Simulate Block and Analyses]] for what each analysis type does.
- Read [[Basic Components]] for the full list of devices and their options.
