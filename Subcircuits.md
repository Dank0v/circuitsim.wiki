# Subcircuits

Build a circuit once, then reuse it as a single black-box block — the mod turns your in-world schematic into a real SPICE `.subckt` and instantiates it with an `X` line, exactly like the built-in [[Amplifier Block]] but defined entirely by you.

Three pieces work together: pin-marking probes, the Converter, and the 5×5 Subcircuit block.

## 1. Mark the terminals

A subcircuit needs named external pins. Place a **Voltage Probe** on each net you want to expose, give it a label (the label becomes the pin name), and tick **"Subcircuit pin"** in the probe dialog. The optional **pin order** number controls the order pins appear in the `.subckt` line and which physical pin they map to on the 5×5 block (order 1 → pin 1, order 2 → pin 2, …; unordered pins come last). You can mark 1–12 pins. A pin net must be named and must not be ground.

## 2. Convert

Place a **Subcircuit Converter** block touching your schematic (it connects to wires like the Simulate Block), right-click it, type a name, and hit **Convert to Subcircuit**. The mod walks the connected circuit, generates a self-contained `.subckt <name> <pins…> … .ends` definition (analysis-independent — full SIN/PULSE specs, models, etc.), snapshots the exact block layout, then **removes the schematic** (and the converter) and hands you a **Subcircuit Chip** item. The chip's tooltip shows the name, pin count, and block count.

## 3. Use the chip

- **Right-click the ground** with the chip to **rebuild the original schematic** block-for-block (values, probe labels, even nested multiblocks are restored). The chip is consumed.
- **Insert it into a Subcircuit block.** Place the 5×5 **Subcircuit** block, right-click it, and drop the chip into the **Chip** slot. The screen shows the generated `.subckt` netlist (scrollable, read-only, with a **Copy** button) and a **3D render of the saved layout** with a zoom slider, so you can see what's inside a chip before using it. The block's top texture reflects the pin count and a floating name tag appears above it (toggle with the labels key, **L**).

## Pins on the 5×5 block

The block exposes **12 pins** around its perimeter — two on each corner cell (on its two outward faces) and one in the middle of each edge — numbered **clockwise from the top-left corner's top face**. Wire connects visually and electrically only to the first *N* pins, where *N* is the loaded chip's terminal count; the rest are inert.

Wire it into a larger circuit (with a Ground and a Simulate Block) and run any analysis — the netlist gets both the embedded `.subckt … .ends` definition and the `X… <name>` instance, so OP / AC / DC / TRAN / NOISE and sweeps all work.

## Seeing inside a chip after a simulation

While [[Operating Point Annotation]] is active (press **K** after an `.OP` run), any Subcircuit block floats a **shrunk 3D copy of its inner circuit** above itself, with each internal device's operating point annotated — you can read the bias of every transistor inside a chip without unpacking it.

> Chips converted with mod versions before 1.5.0 don't carry the device map this feature needs — rebuild and re-convert them once.

## Limitations

- Param/Commands blocks *inside* a converted schematic are not carried into the subcircuit (a subcircuit is just devices).
- Give each subcircuit a distinct name — two **unnamed** subcircuits in the same circuit would both auto-name `subckt1` and collide.
- Component tolerances (see [[Monte Carlo and Tolerances]]) are baked to their nominal value at conversion.
