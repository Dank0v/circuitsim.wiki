# Troubleshooting

## The linter caught something

Before each run the mod checks the circuit and reports problems in plain language:

- **"No ground in the circuit"** — place a **Ground** block. ngspice needs a 0 V reference node or every analysis fails.
- **"Node … connects to only one terminal"** — a floating node: a wire to nowhere or a missing connection.
- **"Node … has no DC path to ground"** — the node only reaches ground through capacitors or current sources. Add a resistor or bias path, or expect a convergence error.

## "singular matrix" / convergence failures

- An **ideal inductor or transformer winding directly across an ideal voltage source** makes the DC operating point unsolvable. Give the inductor a small series resistance (the Inductor edit screen has a field for it; transformer windings default to 1 mΩ).
- A **transformer secondary** is galvanically isolated — it needs its own DC path to ground (a resistor is enough). See [[Transformer and Transmission Line]].

## ngspice doesn't start

The mod runs `ngspice_con` (Windows) / `ngspice` (Linux/Mac) as a subprocess. Open a fresh terminal and check `ngspice_con --version` works; if not, add ngspice's folder to your system `PATH`. See [[Installation and Setup]].

## "ngspice was not found" on Linux, but it works in a terminal

You launch through a **Flatpak** launcher (Prism, etc.), so the game runs sandboxed: its PATH is only `/app/bin:/usr/bin` and it can't see Homebrew's `/home/linuxbrew` or the host's `/usr`. Adding a `flatpak override` that mounts ngspice into the sandbox and puts it on the sandbox PATH fixes it. Full steps: [[ngspice Not Found on Linux (Flatpak)]].

## "Could not find include file …" on Linux

A `.lib`/`.include` path that worked on Windows can fail on Linux for two reasons, usually together:

- **Case sensitivity** — Linux filesystems are case-sensitive, so `OPAMP.LIB` ≠ `opamp.lib`. Match the real filename's case exactly (many PSpice libs are all lowercase).
- **Flatpak sandbox** — a Flatpak launcher can't read your library folder until you grant it. Add `flatpak override --user --filesystem=/path/to/spice-libs:ro <app-id>` and restart.

Full steps: [[Library Paths on Linux (Flatpak)]].

## "can't find model …" with LTspice/KiCad libraries

- Many LTspice library files are **UTF-16**, which ngspice silently loads zero models from. CircuitSim transcodes them automatically in `lt` mode — make sure you're actually in `lt` mode and the path points at the right file.
- **ADI-encrypted LTspice models** (file starts with `<Binary File>`) and **OTA-based op-amp macromodels** (UniversalOpAmp2, newer ADI parts) cannot run outside LTspice at all. Pick a plaintext model — AD8541 is a verified working op-amp.
- Check the model *name* matches what the library defines (`View Netlist` shows exactly what's emitted; the library file shows what's available).

## STB loop gain looks wrong

If the loop-gain plot shows tiny or negative dB where you expect gain, the **Loop Probe is reversed** — its front face must point toward the amplifier output. Rotate it 180°. See [[Stability Analysis (STB)]].

## Subcircuit shows no internal operating points

Chips converted before mod version 1.5.0 don't carry the device map the OP projection needs. Rebuild the schematic from the chip (right-click the ground with it) and re-convert. See [[Subcircuits]].

## Example world circuit won't simulate

Some examples reference `.lib` files by absolute path from the machine they were built on. Update the path in the component or Simulate Block to your own install. See [[Example World]].

## A measurement errors with DERIV

ngspice doesn't support `meas … DERIV` despite documenting it. Use `let d = deriv(sig)` + `meas … FIND d AT=…` — the [[Measurement Builder]]'s "Slope at point" preset does this for you.

## Where to look for raw output

**View Netlist** in the Simulate Block shows the exact deck sent to ngspice — the single most useful debugging tool. You can copy it and run it in desktop ngspice to compare.
