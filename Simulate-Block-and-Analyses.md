# Simulate Block and Analyses

The **Simulate Block** runs the show. Place it anywhere connected to your circuit and right-click it to open the Circuit Analysis screen: an analysis tab strip, per-analysis parameter fields, a temperature row, Monte Carlo settings, compatibility mode, and library path boxes.

Press **Simulate** to run (off-thread — the game doesn't freeze) or **View Netlist** to generate and inspect the SPICE netlist without running; the netlist view has a one-click **Copy** button, handy for debugging or moving a circuit to desktop ngspice.

Before each run a linter checks the circuit for the classic silent killers (no ground, floating nodes, nodes with no DC path to ground) and explains any findings in plain language — see [[Troubleshooting]].

## Analysis types

### OP — DC operating point
Solves the DC bias point. Results are printed to chat, and can be floated over the blocks themselves with the **K** key — see [[Operating Point Annotation]].

### DC — DC sweep
Sweeps a named source (e.g. `V1`, `I2`) over start/stop/step. An **"Enable 2D sweep"** checkbox adds a nested outer source sweep — the classic way to plot MOSFET output characteristics (inner VDS sweep for every VGS step).

### AC — small-signal frequency sweep
Start/stop frequency and points per decade; results plot on a log-frequency axis in the [[Graph Screen]].

### TRAN — transient
Time step and stop time; waveforms open in the [[Graph Screen]], where an **FFT** button can show the spectrum.

### NOISE — small-signal noise
Output node, input source, dec/lin/oct sweep type, and points.

### STB — loop-gain stability
Spectre-style stability analysis using the **Loop Probe** block; reports loop gain, phase margin, and gain margin. Full guide: [[Stability Analysis (STB)]].

## Temperature

A single value (e.g. `27`) or a sweep spec (`20:40:5` or `20,30,40`) — a sweep runs the analysis once per temperature and overlays the curves.

## Monte Carlo

The **Monte Carlo runs** and **seed** row enables statistical runs — see [[Monte Carlo and Tolerances]].

## Compatibility modes and libraries

The mode dropdown (`none`, `hsa`, `psa`, `ki`, `lt`) selects how ngspice parses external model libraries, and the `.lib` / `.include` path boxes point at them. Full guide: [[Model Libraries]].

## Notes

- Sweeps from a Param block run inside a single ngspice process where possible, which is much faster than re-launching per value — see [[Param and Commands Blocks]].
- The Simulate Block keeps its full configuration (per-analysis parameters included) across game reloads.
- You run one simulation at a time. One that takes longer than 3 seconds shows **Still simulating… [Cancel]** in chat; **[Cancel]** or `/circuitsim cancel` stops it.
- Model library paths can be relative to the `circuitsim/libs` folder, so a world simulates on other computers too: see [[Model Libraries]].
