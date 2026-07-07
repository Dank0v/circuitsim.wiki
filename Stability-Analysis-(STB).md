# Stability Analysis (STB)

Loop-gain stability analysis, equivalent to Cadence Spectre's `stb` — measure the loop gain of a feedback amplifier and read off phase margin and gain margin, without breaking the loop yourself.

## How to run it

1. Place a **Loop Probe** block **in series inside the feedback loop** (e.g. between the amplifier output and the feedback network).
2. In the Simulate Block, pick the **STB** tab and set the frequency range (same fields as AC: Fstart, Fstop, points per decade).
3. Simulate.

## What you get

- Bode plots of **loop-gain magnitude (dB)** and **loop-gain phase (degrees)** in the [[Graph Screen]]. Phase is unwrapped, so the −180° crossing is visible instead of hidden by ±180° wraparound.
- Metrics reported directly: **DC loop gain**, **unity-gain frequency (GBW)**, **phase margin** (180° + phase at the unity-gain crossing), and **gain margin** (−dB where the phase crosses −180°).

## The Loop Probe

A 2-pin block. In every *other* analysis (OP, AC, TRAN, …) it behaves as a transparent 0 V short and changes nothing, so you can leave it in the circuit permanently.

**Orientation matters.** The front face must point toward the **amplifier output** (the driving side); the back faces the feedback network. A reversed probe measures 1/T instead of T — if your loop-gain plot shows tiny or negative dB where you expect gain, rotate the probe 180°.

## How it works

The mod performs full **Tian dual-injection**: two AC runs — one with a series voltage injection at the probe, one with a shunt current injection — combined into the true loop gain. All injection sources are 0 V/0 A at DC, so the bias point and loop closure are untouched. Dual injection makes the result correct regardless of the impedance ratio at the probing point (single-injection methods are only accurate where the loop is broken at a very high- or very low-impedance node).

## Tips

- Only one Loop Probe should be active per STB run.
- Probing directly at the op-amp output (low impedance driving the feedback network) is the conventional spot, same as in Spectre.
- STB runs at a single temperature (the first value if a temperature sweep is configured).
