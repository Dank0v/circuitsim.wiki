# Monte Carlo and Tolerances

Monte Carlo answers "what does manufacturing spread do to my circuit?" — the analysis is repeated N times, each run drawing new random component values, and the results are overlaid and summarized statistically.

Available for **OP, AC, DC, and TRAN**. Configure it in the Simulate Block: the **Monte Carlo runs** field sets N (up to 300), and **seed** makes runs reproducible — a blank seed picks a random one and reports it in chat so you can replay an interesting batch.

## Two ways to declare randomness

### 1. Component tolerances

Ideal **resistors, capacitors, and inductors** have a **Tolerance (%)** field in their edit screens. The floating label shows it (e.g. `1kΩ ±5%`).

- Each toleranced component gets its **own independent** Gaussian draw per run, with ±tolerance treated as 3σ.
- Outside Monte Carlo the nominal value is always used — normal simulations stay deterministic.
- Tolerances are baked to nominal when a circuit is converted into a [[Subcircuits|subcircuit chip]].

### 2. Distributions in Param blocks

Declare a variable with an ngspice statistical function and reference it from any component value field:

```
Rv = gauss(10k, 0.05, 3)     ← nominal 10k, relative σ ≈ 5%/3, re-rolled every run
```

Supported: `gauss`, `agauss`, `unif`, `aunif`, `limit`. Note that all components referencing the **same** Param variable share the same draw each run (they track together) — use per-component tolerances when parts should vary independently.

Model libraries with built-in statistical corners (e.g. SKY130 `mc` sections) also re-roll every run.

## Results

- **AC / TRAN / DC** — all N runs overlay in the [[Graph Screen]], collapsed into one sidebar group per signal.
- **OP** — each probe is plotted against run number.
- Every measured scalar (from `meas` lines or the [[Measurement Builder]] — phase margin, GBW, Vout, …) gets a **mean / standard deviation / min / max** summary in chat, and its full distribution is available for plotting.
- The Graph Screen's **Hist** toggle re-bins curves into overlaid histograms — the natural view for Monte Carlo spreads.

## Limitations

- Monte Carlo can't be combined with a swept Param variable; with a temperature sweep only the first temperature is used.
- Maximum 300 runs per batch.
