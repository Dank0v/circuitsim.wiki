# Library Paths on Linux (Flatpak)

**Symptom:** a simulation that worked on Windows now fails with *"Error: Could not find include file `/…/OPAMP.LIB`"* (or a `.lib`/`.include` path the mod otherwise passed through fine), ending in *"fatal error in ngspice, exit(1)"*.

Two Linux-specific things break model-library paths that Windows silently tolerated. Both usually apply at once.

## Cause 1 — filenames are case-sensitive

Windows' filesystem is case-**insensitive**, so `OPAMP.LIB` happily opened a file named `opamp.lib`. Linux filesystems (ext4, btrfs, …) are case-**sensitive**: `OPAMP.LIB` and `opamp.lib` are different names, and the wrong case simply isn't found.

**Fix:** in the Simulate Block's `.lib` / `.include` box, make every path match the real filename **exactly**, including case and extension. Check what's actually on disk:

```bash
ls /path/to/your/spice-libs/
```

Many PSpice/OrCAD library collections ship entirely lowercase (`opamp.lib`, not `OPAMP.LIB`). This also applies to any **nested** `.include` *inside* a vendor library file — if a `.lib` pulls in `SubFile.SUB` with the wrong case, that fails the same way.

## Cause 2 — the Flatpak sandbox can't see your library folder

If you launch through a **Flatpak** launcher, the game runs sandboxed and cannot read arbitrary host folders — including wherever you keep your SPICE libraries. Even with the case corrected, ngspice inside the sandbox can't open the file. (See [[ngspice Not Found on Linux (Flatpak)]] for the same restriction applied to the ngspice binary.)

**Simplest fix:** move or copy the libraries into the `circuitsim/libs` folder of the game folder, which the sandbox can always read, and give the Simulate Block their paths inside it (`opamps/opamp.lib`, `sky130A/libs.tech/combined/sky130.lib.spice tt`). See [Model Libraries](Model-Libraries#the-circuitsimlibs-folder). In Prism, the game folder is `minecraft` inside the folder that the instance's **Folder** button opens. A symbolic link inside `libs` doesn't help: it points outside the sandbox again.

**Or:** grant the sandbox **read** access to the folder holding your libraries, then fully restart the launcher:

```bash
flatpak override --user \
  --filesystem=/home/you/path/to/spice-libs:ro \
  org.prismlauncher.PrismLauncher
```

- Point `--filesystem` at the directory that contains your `.lib`/`.include` files (a parent folder covers everything beneath it). `:ro` (read-only) is enough — the mod copies and normalizes libraries into a temp dir before ngspice reads them; it never writes into your library folder.
- Keep all referenced libraries under a granted directory. If your libs live in several places, add a grant per location, or broaden to your whole home with `--filesystem=home:ro`.
- Adjust the app id (`org.prismlauncher.PrismLauncher`) if you use a different Flatpak launcher.

Confirm the sandbox can now read a specific file:

```bash
flatpak run --command=sh org.prismlauncher.PrismLauncher -c 'test -f /home/you/path/to/spice-libs/opamp.lib && echo OK || echo NOT_FOUND'
```

## Tip: see exactly what path was emitted

**View Netlist** in the Simulate Block shows the exact `.lib`/`.include` lines sent to ngspice — the fastest way to spot a wrong-case or wrong-folder path.

## See also

- [[Model Libraries]] — compatibility modes and the paths boxes
- [[ngspice Not Found on Linux (Flatpak)]] · [[Troubleshooting]]
