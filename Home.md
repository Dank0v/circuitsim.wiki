# CircuitSim Wiki

CircuitSim is a Minecraft Forge mod for **1.20.1** that lets you build and simulate real electronic circuits inside the game. Place component blocks in the world, connect them with wires, and right-click the **Simulate Block** to run a full SPICE simulation powered by [ngspice](https://ngspice.sourceforge.io/).

![Non-inverting amplifier](https://raw.githubusercontent.com/Dank0v/circuitsim/main/gifs/non_inverting.gif)

## Quick start

1. Install the mod (ngspice comes with it) — see [[Installation and Setup]].
2. Open the **Circuit Simulator** creative tab and build a circuit — see [[Getting Started]].
3. Right-click the **Simulate Block**, pick an analysis, and hit **Simulate** — see [[Simulate Block and Analyses]].

The fastest way to explore is the ready-made [[Example World]].

## Pages

### Setup
- [[Installation and Setup]] — requirements, installing the mod, where ngspice goes, settings
- [[Getting Started]] — building and simulating your first circuit
- [[Example World]] — pre-built example circuits
- [[Multiplayer and Servers]] — servers and LAN worlds: who gets which ngspice commands, libraries, cancelling a run

### Components
- [[Basic Components]] — resistors, capacitors, inductors, sources, diode, switch, probes
- [[Controlled Sources and Sim Link]] — VCVS, VCCS, CCVS, CCCS, Sim Link block
- [[Transistors and IC Components]] — discrete MOSFETs/BJTs and IC/PDK devices
- [[Transformer and Transmission Line]] — coupled inductors and transmission lines
- [[Amplifier Block]] — the 5×5 op-amp block
- [[Subcircuits]] — turn your own circuits into reusable chips

### Simulation
- [[Simulate Block and Analyses]] — OP, DC, AC, TRAN, NOISE, STB, temperature, netlist viewer
- [[Param and Commands Blocks]] — variables, parameter sweeps, raw ngspice commands
- [[Stability Analysis (STB)]] — loop-gain analysis with the Loop Probe
- [[Monte Carlo and Tolerances]] — statistical runs and component tolerances
- [[Operating Point Annotation]] — in-world bias-point display on the K key

### Results & tools
- [[Graph Screen]] — plots, cursors, FFT, histograms, CSV export
- [[Measurement Builder]] — LTspice-style .meas editor
- [[Model Libraries]] — SKY130 PDK, KiCad mode, LTspice mode, PSpice/HSPICE libs, the `circuitsim/libs` folder
- [[Troubleshooting]] — common errors and how to fix them
