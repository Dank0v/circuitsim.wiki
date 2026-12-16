# Installation and Setup

## Requirements

- Minecraft **1.20.1**
- Minecraft Forge **47.3.0**
- Java **17**

That's all: ngspice, the simulator the mod runs, comes inside the mod for Windows (x64) and Linux (x64 and ARM64). On macOS or any other system, install [ngspice](https://ngspice.sourceforge.io/) and put `ngspice` on your `PATH`, or set its full path as `executable` in the [settings](#settings); the mod uses that one instead. (CircuitSim 1.5.0 and older don't bundle ngspice and always need it on `PATH`.)

## Method 1: Download the release

1. Install **Java 17** and **Minecraft Forge 47.3.0** for Minecraft 1.20.1.
2. Grab the [latest release jar](https://github.com/Dank0v/circuitsim/releases/latest).
3. Put the jar into your Minecraft `mods/` folder.

## Method 2: Build from source

1. Install **Java 17** and **Minecraft Forge 47.3.0** for Minecraft 1.20.1.
2. Clone the repository:

   ```bash
   git clone https://github.com/Dank0v/circuitsim.git
   cd circuitsim
   ```

3. Put ngspice for each platform you want in the jar into `ngspice-dist/<platform>/`. Platforms you leave out fall back to an ngspice on `PATH`.

   ```bash
   # Windows: repackages the official ngspice release (needs bash, curl, 7z)
   ngspice/fetch-ngspice-windows.sh ngspice-dist/windows-x86_64

   # Linux or macOS, built from source (needs a C/C++ compiler and make)
   # platforms: linux-x86_64, linux-aarch64, macos-aarch64, macos-x86_64
   ngspice/build-ngspice-unix.sh linux-x86_64 ngspice-dist/linux-x86_64
   ```

   Build Linux binaries on an old distribution so they also run on newer ones. The repository's GitHub Actions workflow builds the Linux ones on AlmaLinux 8, fetches the Windows one, and then builds the jar.

4. Build:

   ```bash
   # Windows
   gradlew.bat build
   # Linux / Mac
   ./gradlew build
   ```

5. The compiled jar lands in `build/libs/` (named `circuitsim-x.x.x.jar`). Drop it into your `mods/` folder and launch the game.

`build` runs the tests first; `./gradlew test` runs only them. They compare generated netlists with `src/test/resources/golden/`, simulate in the ngspice of `ngspice-dist/` (skipped when there is none for your platform), and check the server-command rules, packet splitting, the block assets, and that nothing a dedicated server loads reaches client-only code. After an intended change to the netlists, `./gradlew test -PupdateGolden` rewrites the expected files; review that diff before committing it. Add `-PtestOutput` to see what the tests print. The GitHub Actions workflow runs the tests on Windows and both Linux platforms before it builds the jar.

## Where ngspice goes

The first simulation unpacks ngspice into a `circuitsim` folder in your game folder (the server folder on a dedicated server); the work files of each run are created there too and deleted when it ends. On Windows, if the game folder's path contains non-English characters (for example a Cyrillic user name), ngspice and the work files go to `C:\ProgramData\CircuitSim` instead: ngspice on Windows can't load its parts from such paths.

The same `circuitsim` folder holds:

- `libs/`, for model libraries, created when a world starts. Library paths that aren't full paths point in here (see [Model Libraries](Model-Libraries#the-circuitsimlibs-folder)). It stays in the game folder on every system, Cyrillic path or not: ngspice reads libraries from any path.
- `exports/`, for graphs saved as CSV (see [[Graph Screen]]).

## Settings

`config/circuitsim-common.toml` in the game folder (the server folder on a dedicated server):

```toml
[ngspice]
	# "bundled" (default), "system" for the ngspice on PATH, or the full path of an ngspice executable
	executable = "bundled"
	# a simulation still running after this many seconds is stopped
	timeoutSeconds = 300

[security]
	# who may use every ngspice command and include any file: "auto" (default), "ops", "everyone" or "nobody"
	fullAccess = "auto"
	# folders, besides circuitsim/libs, that everyone may include model libraries from
	allowedLibraryDirs = []
```

Set `executable` to `"system"` or to a full path if you want a particular ngspice build, for example one with extra code models. On Windows the console binary is called `ngspice_con.exe`.

The `[security]` settings matter on servers: [[Multiplayer and Servers]] explains them. In single player, `auto` gives you every feature.

## Next steps

- Build your first circuit: [[Getting Started]]
- Or load the ready-made [[Example World]]
