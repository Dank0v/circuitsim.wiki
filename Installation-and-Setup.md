# Installation and Setup

## Requirements

- Minecraft **1.20.1**
- Minecraft Forge **47.3.0**
- Java **17**
- [ngspice](https://ngspice.sourceforge.io/) installed and available on your system `PATH`

## Method 1: Download the release

1. Install **Java 17** and **Minecraft Forge 47.3.0** for Minecraft 1.20.1.
2. Install [ngspice](https://ngspice.sourceforge.io/) and make sure `ngspice_con` (Windows) or `ngspice` (Linux/Mac) runs from a terminal.
3. Grab the [latest release jar](https://github.com/Dank0v/circuitsim/releases/latest).
4. Put the jar into your Minecraft `mods/` folder.

## Method 2: Build from source

1. Install **Java 17** and **Minecraft Forge 47.3.0** for Minecraft 1.20.1.
2. Install ngspice as above.
3. Clone and build:

   ```bash
   git clone https://github.com/Dank0v/circuitsim.git
   cd circuitsim
   # Windows
   gradlew.bat build
   # Linux / Mac
   ./gradlew build
   ```

4. The compiled jar lands in `build/libs/` (named `circuitsim-x.x.x.jar`). Drop it into your `mods/` folder and launch the game.

## Checking the ngspice install

The mod launches ngspice as a subprocess for every simulation. On Windows the console binary is called `ngspice_con.exe`; make sure the folder containing it is on your `PATH` (open a new terminal and type `ngspice_con --version`). On Linux/macOS the binary is plain `ngspice`.

If a simulation reports that ngspice could not be started, this is almost always a `PATH` problem — see [[Troubleshooting]].

**On Linux with a Flatpak launcher** (Prism, etc.), the game runs sandboxed and can't see ngspice on your normal PATH — this needs a `flatpak override`, not a PATH change. See [[ngspice Not Found on Linux (Flatpak)]].

## Next steps

- Build your first circuit: [[Getting Started]]
- Or load the ready-made [[Example World]]
