# Model Libraries

Real device models come from external SPICE libraries. The Simulate Block's **compatibility mode** dropdown tells ngspice how to parse them, and the **`.lib` / `.include` paths** boxes say where they are (one path per line).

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

> **Tip:** libraries are referenced by absolute path. Circuits copied between machines (like some [[Example World]] examples) need their paths updated to the local install.

> **On Linux:** paths are case-sensitive (`OPAMP.LIB` ≠ `opamp.lib`), and a Flatpak launcher must be granted access to your library folder. See [[Library Paths on Linux (Flatpak)]].
