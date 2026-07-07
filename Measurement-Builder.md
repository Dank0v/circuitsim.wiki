# Measurement Builder

An LTspice-style editor for ngspice `meas` lines — open it with the **Measure…** button in the Commands Block edit screen. It writes the generated lines into the Commands Block, so they run with every simulation.

## Three tabs

### Measure
Builds a single `meas` statement from a form — pick the measurement genre (max/min/average/RMS/peak-to-peak, value at a point, crossing/trigger-target delay, …), the analysis, and the signal.

### Functions
An expression palette of ngspice's math functions that emits either a named plot (`plot NAME = fn(...)` → a new curve in the [[Graph Screen]]) or `let` + `print` lines for scalar results.

### Presets
Multi-line recipes for the common characterization tasks:

- AC amplifier report (gain, bandwidth, phase margin…)
- Rise / fall time
- Propagation delay
- Period / frequency
- Overshoot
- THD
- Slope at a point

## Signal picker

Every signal field has a picker listing what actually exists in your circuit: voltage probes (`v(label)`), current probes, source currents, and already-defined plot names — no guessing at net names.

## Test button

**Test** runs your configured analysis (using the Simulate Block's saved settings) with the candidate measurement lines appended, off-thread, and shows each measurement's resulting value right in the editor — you know the line works before saving it.

> Test uses the **saved** Commands-block text plus your candidate lines; save the block first if your measurement depends on other lines you just typed.

## Notes

- Measured scalars are also the values that get mean/σ/min/max statistics in [[Monte Carlo and Tolerances|Monte Carlo]] runs.
- ngspice does not support `meas ... DERIV` — use the "Slope at point" preset, which works around it with `let d = deriv(sig)`.
