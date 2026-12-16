# Model Libraries

Real device models come from external SPICE libraries. The Simulate Block's **compatibility mode** dropdown tells ngspice how to parse them, and the **`.lib` / `.include` paths** boxes say where they are (one path per line): a full path, or a path inside the [`circuitsim/libs` folder](#the-circuitsimlibs-folder).

| Mode | For |
|------|-----|
| `none` | plain ngspice syntax |
| `hsa` | HSPICE-style libraries (e.g. foundry PDKs), multiple `.lib` paths |
| `psa` | PSpice libraries (e.g. OrCAD `.lib` files), multiple `.include` paths |
| `ki` | KiCad's model libraries |
| `lt` | LTspice's model libraries |

## SKY130 PDK (hsa)

IC components support the SkyWater **SKY130A** PDK: select `sky130A` on the IC component itself (W/L in microns, NF editable — see [[Transistors and IC Components]]), set mode `hsa`, and point the `.lib` path at your PDK install. Libraries with statistical `mc` sections participate in [[Monte Carlo and Tolerances|Monte Carlo]] runs.

## PSpice (psa)

Multi-line `.include` box for PSpice libs such as OrCAD's `OPAMP.LIB`. Libraries with non-UTF-8 characters are cleaned up locally before ngspice sees them.

## KiCad mode (ki)

Uses the same PSpice+LTspice translation KiCad itself applies to included files.

- The paths box is **pre-filled with the installed KiCad's built-in `Simulation_SPICE.sp`** (generic op-amps etc., auto-discovered from the newest KiCad under Program Files). Add KiCad demo/vendor `.lib`/`.mod` files per project.
- Discrete MOSFET/BJT/diode blocks **auto-detect** whether the library defines the part as a `.model` card (e.g. VDMOS power FETs like the IRF series) or a `.subckt` macromodel (e.g. KiCad's BC337-style BJTs, packaged diodes) and emit the right SPICE device automatically.
- The [[Amplifier Block]]'s pin order matches KiCad's 5-pin op-amp convention (IN+ IN− VCC VEE OUT) directly.

## LTspice mode (lt)

Reads the installed LTspice's own model collection (auto-discovered under `%LOCALAPPDATA%\LTspice\lib`, with the old Documents location as fallback).

- Pre-fills the component databases `cmp\standard.dio`, `standard.bjt`, `standard.mos` — thousands of diode, BJT, and VDMOS MOSFET cards (1N4148, 2N3904, IRFZ44N, …). Add vendor `.sub`/`.lib` macromodels from `sub\` as needed.
- **UTF-16 files are transcoded automatically.** This matters: ngspice silently loads *zero* models from UTF-16 files without any error, and much of LTspice's library is UTF-16.
- LTspice `TABLE(...)` behavioral sources are rewritten to ngspice `pwl(...)` automatically.
- **What cannot run outside LTspice:** ADI-encrypted models (files starting with `<Binary File>` — the majority of the `sub\` collection) and OTA-based macromodels (UniversalOpAmp2 and newer ADI op-amps using LTspice's proprietary `A ... OTA` device). Plaintext, OTA-free models work — **AD8541** is a verified working vendor op-amp for the Amplifier block.

## Free-form includes

Any mode with a paths box accepts arbitrary library files — the mod hands them to ngspice with the chosen compatibility translation. Diode/transistor blocks reference models by name; see [[Basic Components]] and [[Transistors and IC Components]].

## The circuitsim/libs folder

Starting a world creates a `circuitsim/libs` folder in the game folder (the server folder on a dedicated server). A path in the paths boxes that isn't a full path names a file in there, in any mode:

```
opamps/opamp.lib
sky130A/libs.tech/combined/sky130.lib.spice tt
```

- **Portable.** A circuit that names its libraries this way simulates on every computer that has the same files in its `circuitsim/libs`, whatever the user name or the operating system. Full paths keep working, but they tie a circuit to one computer: circuits copied between machines (like some [[Example World]] examples) then need their paths updated.
- **No Flatpak override.** The folder is inside the game folder, which a Flatpak launcher can always read.
- **Servers.** Players without full access can only include libraries from this folder, and from the folders the server lists in `allowedLibraryDirs`. Put the server's libraries here; see [[Multiplayer and Servers]]. The full paths that KiCad and LTspice modes fill in count as outside it.
- **Folders inside work.** Use `/` between folder names; Windows accepts it too.

> **On Linux:** paths are case-sensitive (`OPAMP.LIB` ≠ `opamp.lib`), and a Flatpak launcher can't read library folders outside the game folder until you grant access. See [[Library Paths on Linux (Flatpak)]].
