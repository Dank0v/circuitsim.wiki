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

## On a server

ngspice commands can also run programs (`shell`), read scripts (`source`) and write files (`wrdata`, `write`, `>`). The simulation runs on the server, so on a server only players with full access may use them: by default nobody on a dedicated server, and the host in a LAN world (see [[Multiplayer and Servers]]). Everyone else may use these commands in a Commands block:

| Kind | Commands |
|---|---|
| Analyses | `run` `op` `ac` `dc` `tran` `noise` `pz` `sens` `tf` `disto` `sp` `pss` |
| Output to the screen | `print` `echo` `show` `showmod` `display` `listing` `asciiplot` `plot` `fourier` `meas` `measure` `version` `rusage` `inventory` `status` |
| Vectors and plots | `let` `unlet` `compose` `linearize` `fft` `spec` `psd` `cross` `transpose` `destroy` `setplot` `setscale` `save` `deftype` `settype` `define` `undefine` |
| Variables and control flow | `set` `unset` `shift` `strcmp` `foreach` `end` `if` `else` `while` `repeat` `dowhile` `break` `continue` `label` `goto` |
| Changing the circuit | `alter` `altermod` `alterparam` `reset` `remcirc` `setcirc` `option` `options` `setseed` `mc_source` |
| Stepping | `stop` `resume` `step` `trace` `iplot` `delete` `quit` `exit` |

Also refused:

- `<` and `>` outside `let`, `if`, `while` and `dowhile`: anywhere else ngspice reads them as output redirection into a file.
- Backquotes: ngspice runs the text inside them as a shell command.
- A `$variable` that the deck doesn't set itself with `set`, `foreach` or `strcmp`. ngspice's own variables, such as `$curplot`, are refused too.
- `altermod … file=`, and `file=`, `input_file=` or `state_file=` parameters in the netlist part.
- `.include` and `.lib` of files outside the server's `circuitsim/libs` (see [[Model Libraries]]).

A refused simulation doesn't start. Its message names the line and the reason, e.g. *"Line 14: 'shell' isn't allowed on this server (only simulation and output commands are)."*
