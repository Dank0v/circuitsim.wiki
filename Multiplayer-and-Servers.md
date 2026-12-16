# Multiplayer and Servers

CircuitSim works on dedicated servers and in LAN worlds. A simulation runs where the world runs, on the server, and the server sends the results to the player who started it. Every player needs the same CircuitSim version as the server: Forge refuses the connection otherwise.

## Full access

ngspice can do more than simulate. Its `shell` command runs programs, `source` reads scripts, and `wrdata`, `write` and `>` write files, all on the computer that simulates. On a server that computer is the server, so these commands are kept for players with **full access**. `fullAccess` in the server's `config/circuitsim-common.toml` decides who that is:

| Value | Full access for |
|---|---|
| `auto` (default) | the player in single player, and the host of a LAN world; nobody on a dedicated server |
| `ops` | as `auto`, plus operators of permission level 4 (what `/op` gives on a dedicated server by default) |
| `everyone` | every player. Only on a server where you would give each of them a shell on that computer |
| `nobody` | nobody, not even in single player |

Players without full access still get every analysis, sweeps, Monte Carlo, the Measurement Builder, and Commands blocks made of simulation and output commands; the list is under [On a server](Param-and-Commands-Blocks#on-a-server). A simulation that uses anything else doesn't start, and the message names the line.

## Model libraries on a server

A library path in the Simulate Block names a file **on the server**, not on the player's computer.

- Put the server's libraries into `circuitsim/libs` in the server folder (created when the server starts) and give the Simulate Block their paths inside it, e.g. `sky130A/libs.tech/combined/sky130.lib.spice tt`. See [Model Libraries](Model-Libraries#the-circuitsimlibs-folder).
- Players without full access can include files from that folder only, and from the folders in `allowedLibraryDirs`:

  ```toml
  [security]
  	allowedLibraryDirs = ["/opt/pdk/sky130A/libs.tech"]
  ```

  A path that leaves these folders, through `..` or a symbolic link, is refused too.
- A circuit built in single player with relative library paths simulates on the server as long as the server has the same files in its `circuitsim/libs`.

## For every player

- **One simulation at a time.** A run still going after 3 seconds shows **Still simulating… [Cancel]** in chat; click **[Cancel]**, or type `/circuitsim cancel`. Other players' simulations run alongside, one each, and `timeoutSeconds` stops any run that takes too long.
- **Blocks are used within reach**, and their settings change only where the player could build: spawn protection and adventure mode prevent it. An adventure-mode player can still simulate; the settings they choose aren't saved in the block.
- **Results belong to their player.** The chat links of a simulation open its output and graphs only for the player who ran it (operators can open any). The server keeps each player's 10 most recent results, 40 in all, until it restarts.
- **Big results** travel in pieces, up to 64 MB per graph or output. Above that, the player gets a message instead of the graph.
- **CSV exports** go to the player's own computer (see [[Graph Screen]]).

## Checklist for server owners

1. Put the same CircuitSim jar on the server and on every client.
2. Leave `fullAccess = "auto"` unless you trust each player with a shell on the server's computer.
3. Copy model libraries into the server's `circuitsim/libs` (or list their folders in `allowedLibraryDirs`), and tell players the paths.
4. Lower `timeoutSeconds` if long simulations would use too much of the server's CPU. The default is 300 s.
