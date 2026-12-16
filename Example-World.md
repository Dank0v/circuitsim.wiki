# Example World

The repository ships a ready-to-play save in [`example_world/`](https://github.com/Dank0v/circuitsim/tree/main/example_world) containing pre-built example circuits — the quickest way to see the mod in action. The examples range from simple passive circuits up to controlled sources, the [[Amplifier Block]], and IC/PDK components.

## Loading it

1. Install the mod — see [[Installation and Setup]].
2. Copy the **`Zaza The Creator`** folder from `example_world/` into your Minecraft `saves/` directory:
   - **Windows:** `%appdata%\.minecraft\saves\`
   - **Linux:** `~/.minecraft/saves/`
   - **macOS:** `~/Library/Application Support/minecraft/saves/`
3. Launch the game and open the **Zaza The Creator** world from the singleplayer list.
4. Walk up to a circuit, right-click its **Simulate Block**, and read the results in chat (or open the [[Graph Screen]] for AC/TRAN sweeps).

## Note on library paths

Some examples use a PDK or external SPICE library and reference `.lib` files by **absolute path**. Those paths point at the machine the world was built on — open the relevant component (or the Simulate Block's `.lib` field) and update the path to your own install before those circuits will simulate. A path inside the game folder's `circuitsim/libs` folder (e.g. `sky130A/libs.tech/combined/sky130.lib.spice tt`) works on every computer that has the library there. See [[Model Libraries]].
