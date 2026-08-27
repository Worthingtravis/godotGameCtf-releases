# Godot Game CTF — downloads

Builds of a two-team capture-the-flag shooter with a build phase: fortify with
gravity-gun panels, then fight over the flags.

**[Download the latest release](../../releases/latest)**

- **Windows** — unzip, run `GodotGameCtf.exe`. SmartScreen will warn that the
  build is unsigned: *More info → Run anyway*.
- **Linux** — unzip, `chmod +x GodotGameCtf.x86_64`, run it.

Controls are in the `README.txt` beside the binary.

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
