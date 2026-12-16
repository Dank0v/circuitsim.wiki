# ngspice Not Found on Linux (Flatpak)

> **Most players don't need this page.** CircuitSim versions after 1.5.0 bring their own ngspice, which runs inside the Flatpak sandbox. This page is for when you run your own ngspice instead: `executable = "system"` or a path in `config/circuitsim-common.toml`, or CircuitSim 1.5.0 and older.

**Symptom:** the Simulate Block reports *"ngspice was not found. Please install ngspice and ensure `ngspice_con.exe` (or `ngspice`) is on your PATH"* — even though `ngspice --version` runs fine in your terminal.

## Why it happens

If you launch Minecraft through a **Flatpak** launcher (Prism Launcher from Flathub, and most other Flatpak launchers), the game — and the ngspice subprocess the mod tries to start — runs **inside the Flatpak sandbox**. The sandbox has:

- its **own PATH**, typically just `/app/bin:/usr/bin` — your shell's PATH is not inherited, and
- its **own filesystem view** — it does *not* mount `/home/linuxbrew` (Homebrew) or the host's `/usr`, so binaries installed there are invisible.

So the mod's detection probe (`ngspice -v`) fails to launch, and you get the "not found" error. It works in a terminal because an interactive shell has both the PATH entry and full filesystem access; the sandbox has neither.

You can confirm what the sandbox sees:

```bash
flatpak run --command=sh org.prismlauncher.PrismLauncher -c 'echo $PATH; command -v ngspice || echo NOT_FOUND'
```

## Fix (Homebrew ngspice + Flatpak override)

[Homebrew](https://brew.sh/) installs ngspice to a fixed prefix (`/home/linuxbrew/.linuxbrew`) that a Flatpak override can mount into the sandbox at the same path — cleaner than distro packages, whose `/usr/bin` the sandbox replaces.

1. Install ngspice: `brew install ngspice`
2. Grant your launcher's sandbox read access to Homebrew **and** put it on the sandbox PATH (one command; adjust the app id if you use a different launcher):

   ```bash
   flatpak override --user \
     --filesystem=/home/linuxbrew/.linuxbrew:ro \
     --env=PATH=/app/bin:/usr/bin:/home/linuxbrew/.linuxbrew/bin \
     org.prismlauncher.PrismLauncher
   ```

   `/app/bin:/usr/bin` is the sandbox's own default PATH — keep it and append Homebrew's `bin`.
3. **Fully quit and relaunch the launcher** (the sandbox environment is set at launch, so an in-progress instance won't pick it up).

Verify it took effect in a fresh sandbox:

```bash
flatpak run --command=sh org.prismlauncher.PrismLauncher -c 'command -v ngspice && ngspice -v </dev/null | head -2'
```

The persisted override lives at `~/.local/share/flatpak/overrides/org.prismlauncher.PrismLauncher`; if ngspice detection ever breaks again, check that file still contains the two lines.

## Non-Flatpak launchers

A **native** (non-sandboxed) launcher — the official launcher, a distro-packaged/`.jar` MultiMC/Prism, etc. — has no sandbox, so you only need ngspice on the PATH the launcher process inherits. Note that a GUI-launched process does **not** get your interactive-shell PATH (Homebrew's `brew shellenv` only runs in login/interactive shells), so either launch the game from a terminal, or add Homebrew to your desktop session's environment (e.g. via `~/.config/environment.d/`).

## See also

- [[Library Paths on Linux (Flatpak)]] — the same sandbox restriction affects `.lib`/`.include` files
- [[Installation and Setup]] · [[Troubleshooting]]
