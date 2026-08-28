# Godot Game CTF — downloads

Builds of a two-team capture-the-flag shooter with a build phase: fortify with
gravity-gun panels, then fight over the flags.

![A player clears their own fort wall, swaps to a rifle and sprints past](media/assault.gif)

**[Download the latest release](../../releases/latest)**

- **Windows** — unzip, run `GodotGameCtf.exe`. SmartScreen will warn that the
  build is unsigned: *More info → Run anyway*.
- **Linux** — unzip, `chmod +x GodotGameCtf.x86_64`, run it.

Controls are in the `README.txt` beside the binary.

## What a match looks like

Every clip here is the game's own front door recorded as it runs — the same
diorama the menu plays behind itself, so nothing in them is staged art.

| | |
|---|---|
| ![Two players building a fort out of panels at a crossing](media/build.gif) | **Build.** Panels come out of a gravity gun on a budget. Aim one, tip it onto a fort angle, freeze it. Blocks are indestructible while the clock runs. |
| ![Two players trading fire either side of a fort wall](media/standoff.gif) | **Fight.** The shutter comes down, the fort stops being immune, and the only way into somebody's wall is through it — or a five second hold in front of it. |
| ![A player fires a rocket at their feet and lands on a shop roof](media/rocket.gif) | **Get above it.** A rocket at your own feet costs a slice of health and buys a roof. Height is a route the fort was not built against. |

## Playing together

`PLAY ALONE` needs no network at all. To play together, one player hosts and
reads out an address; the other types it into `JOIN` — **before** the host
starts the match, since late joining is not implemented yet.

The game speaks UDP on port 27015 and has no relay, so the host has to be
reachable: a [Tailscale](https://tailscale.com) tailnet, the same LAN, or a
forwarded port.

## Known limits

- No late joining — join before the match starts.
- Movement is authored by each client, so play with people you trust.
- Builds are unsigned; some antivirus false-positives Godot exports.

---

This repository holds **downloads only**. The game's source is kept elsewhere.
Kenney assets under CC0; engine is [Godot](https://godotengine.org) 4.6.3 (MIT).
