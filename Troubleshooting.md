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

The mod brings its own ngspice for Windows and Linux (see [[Installation and Setup]]), so this normally only happens when:

- **you're on another platform** (e.g. macOS, FreeBSD, 32-bit, Linux on RISC-V): the error says the mod has no ngspice for it. Install ngspice and put it on your `PATH`. If the launcher doesn't see your `PATH` (common on macOS, where apps started from the Dock don't get your terminal's `PATH`), set the full path of ngspice as `executable` in `config/circuitsim-common.toml` instead.
- **`executable` in `config/circuitsim-common.toml` is `"system"` or a path**: that ngspice must exist. Set it back to `"bundled"` to use the mod's own. On Windows the console binary is `ngspice_con.exe`; check it runs from a fresh terminal with `ngspice_con --version`.
- **the mod couldn't unpack its ngspice** (the error says so and why): usually a full disk, a game folder you can't write to, or an antivirus that removed the file. The mod checks the files before every run and unpacks them again if one is missing or damaged; the folder is `circuitsim/ngspice` in your game folder, or `C:\ProgramData\CircuitSim\ngspice` on Windows when the game folder's path has non-English characters.

To see which ngspice the mod picked, search the game log (`logs/latest.log`) for `CircuitSim runs`. It is written at the first simulation and again whenever the choice changes, e.g. `CircuitSim runs the ngspice bundled with the mod (windows-x86_64): …`, or `CircuitSim runs ngspice from PATH, because this build has no ngspice for …: …`.

## "ngspice ran longer than … s and was stopped"

The run hit the time limit, 300 s by default. A long transient with a tiny time step, a big sweep or Monte Carlo can legitimately take longer: raise `timeoutSeconds` in `config/circuitsim-common.toml`. If a small circuit hits it, the simulation is probably stuck instead; check the circuit and the analysis settings.

## A simulation takes too long / "Your previous simulation is still running"

Each player runs one simulation at a time. A run still going after 3 seconds shows **Still simulating… [Cancel]** in chat: click **[Cancel]**, or type `/circuitsim cancel`, to stop it. ngspice is stopped at once and the chat says *"Simulation cancelled."* Starting another simulation while one runs only repeats the message with its **[Cancel]** link.

## "… isn't allowed on this server"

The simulation runs on the server, and you don't have full access there, so ngspice commands that run programs or write files are refused. So is anything that reads files outside the server's library folder. The message names the line. The allowed commands are listed under [On a server](Param-and-Commands-Blocks#on-a-server); who has full access is set by the server ([[Multiplayer and Servers]]). In single player this appears only when `fullAccess = "nobody"` is set.

## "Library '…' isn't in circuitsim/libs"

On a server where you don't have full access, model libraries must be in the server's `circuitsim/libs` folder (or a folder the server lists in `allowedLibraryDirs`), and the Simulate Block must name them by their path inside that folder, e.g. `opamps/opamp.lib`. Ask the server owner to put the file there. See [Model Libraries](Model-Libraries#the-circuitsimlibs-folder).

## "That result belongs to another player" / "Session expired"

The chat links of a simulation open its output and graphs only for the player who ran it (operators can open any). The server keeps the last 10 results of each player, and 40 in all, until it restarts. An older link says *"Session expired"*: run the simulation again.

## "This graph is too big to show" / "This output is too long to show"

A graph or an output text the server sends can be up to 64 MB. Above that, the mod sends nothing and says so. Simulate fewer points (a larger time step, fewer sweep values or Monte Carlo runs) or fewer probes.

## "ngspice was not found" on Linux, but it works in a terminal

Only with `executable = "system"` or a path in the config (or CircuitSim 1.5.0 and older): you launch through a **Flatpak** launcher (Prism, etc.), so the game runs sandboxed: its PATH is only `/app/bin:/usr/bin` and it can't see Homebrew's `/home/linuxbrew` or the host's `/usr`. Adding a `flatpak override` that mounts ngspice into the sandbox and puts it on the sandbox PATH fixes it. Full steps: [[ngspice Not Found on Linux (Flatpak)]]. The bundled ngspice runs inside the sandbox and needs none of this.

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

Some examples reference `.lib` files by absolute path from the machine they were built on. Update the path in the component or Simulate Block to your own install, or copy the library into the `circuitsim/libs` folder and give its path inside that folder, which then works on every computer. See [[Example World]] and [Model Libraries](Model-Libraries#the-circuitsimlibs-folder).

## A measurement errors with DERIV

ngspice doesn't support `meas … DERIV` despite documenting it. Use `let d = deriv(sig)` + `meas … FIND d AT=…` — the [[Measurement Builder]]'s "Slope at point" preset does this for you.

## Where to look for raw output

**View Netlist** in the Simulate Block shows the exact deck sent to ngspice — the single most useful debugging tool. You can copy it and run it in desktop ngspice to compare.
