# Param and Commands Blocks

## Param Block

The Param Block declares simulation variables — one per line, as `name = value` (parentheses around a declaration are fine too). To use a variable, type its name into a component's value field (or W/L/mult/NF on IC devices).

```
Scalar:                    Rload = 1k
Sweep range (start:stop:step):  Rload = 1k:5k:1k
Sweep list:                Rload = 1k,2k,5k
```

- **Scalars** are emitted as `.param` lines in the netlist (so Commands-block expressions can use them) and substituted into every component that references them. Handy for "set five resistors from one place".
- **A range or list turns the variable into a sweep**: the analysis runs once per value and the graph overlays one labelled curve per value (`vout@2kΩ`, …).
- **Only one variable may be swept at a time.** Declaring two swept variables is an error (the message names both). Malformed lines are flagged with their line numbers when you hit Save — nothing simulates until the block parses cleanly.
- Multiple components can share one variable — two resistors referencing `Rs` sweep together, perfectly matched.
- **Statistical distributions** (`Rv = gauss(10k, 0.05, 3)`, also agauss/unif/aunif/limit) are passed through as `.param` lines and re-rolled every Monte Carlo run — see [[Monte Carlo and Tolerances]].

### How sweeps run

Ordinary value sweeps run inside a **single ngspice process** using a `.control` loop (`foreach` → `alterparam` → `reset` → `run`) — much faster than re-launching ngspice per value. Sweeps of IC W/L/mult/NF parameters, multi-temperature runs, and 2D DC sweeps automatically fall back to the classic one-run-per-value engine.

## Commands Block

A multi-line block of **raw ngspice commands** injected verbatim into the netlist's `.control` section — `let`, `print`, `meas`, `echo`, whatever ngspice accepts in batch mode.

- Node names come from **Voltage Probe labels**: a net only has a name if a labelled probe sits on it, so `v(out)` works only if some probe is labelled `out`.
- `plot name = expression` lines are translated into named curves that appear in the [[Graph Screen]] (raw `plot` is ngspice's desktop graphics command and wouldn't work in-game).
- Scalar `.param` variables from Param blocks are visible to your expressions.
- Don't want to hand-write `meas` lines? The **Measure…** button opens the [[Measurement Builder]], which generates them from forms and presets and can test them live.

### ngspice quirks worth knowing

- `meas ... DERIV` is not supported by ngspice despite being documented — use `let d = deriv(sig)` + `meas ... FIND d AT=...` instead (the Measurement Builder's "Slope at point" preset does exactly this).
- `par('expr')` doesn't work inside `.control` blocks — use `let` lines.
