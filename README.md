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

**PLAY ALONE** is the first button on the lobby and needs no network at all.

Everything else goes over **Steam**, and only over Steam: both of you need it
running and signed in, and Valve's relay does the rest — it punches NAT and
carries the session when it cannot, so it works from a sofa in another country
with nothing forwarded and nothing installed beyond Steam itself. There is no
address to type, no port to open and no router to understand.

One of you presses **HOST A SESSION**, then **INVITE A FRIEND**, then **INVITE**
beside their name. It arrives as an ordinary Steam invitation, works whether or
not they have the game open, and accepting it drops them straight into your
session.

It works from the other end too. **STEAM FRIENDS** puts a **JOIN** button beside
anyone hosting right now, and **OPEN SESSIONS** lists everyone else playing,
friend or not. If you would rather read a number out, your SteamID is at the
bottom of the lobby the whole time and the **STEAM ID** box takes it.

Then start the match — and wait until you both see each other in the roster
first, because late joining is refused on purpose.

Without Steam the session controls are greyed rather than hidden, and the line
where your SteamID would be says what is wrong instead.

## Known limits

- **Both of you need the same version.** The map is generated from a seed, so
  two builds that disagree about the generator build different cities from the
  same number — a session refuses a peer on another version and names both.
  Rows in OPEN SESSIONS say `NEEDS <version>` before you click.
- **No late joining** — join before the host starts the match.
- **Steam is the only way to play together.** No LAN, no direct IP; a player
  without Steam gets PLAY ALONE.
- Movement is authored by each client, so play with people you trust.
- Builds are unsigned; some antivirus false-positives Godot exports.

---

This repository holds **downloads only**. The game's source is kept elsewhere.
Engine is [Godot](https://godotengine.org) 4.6.3 (MIT).

Every model, texture and sound in the clips above is by
**[Kenney](https://kenney.nl/assets)**, released **CC0 1.0** — free for anything,
no attribution required. The city is
[City Kit · Roads](https://kenney.nl/assets/city-kit-roads) and
[City Kit · Commercial](https://kenney.nl/assets/city-kit-commercial), the
characters are [Mini Characters](https://kenney.nl/assets/mini-characters), the
guns are the [Blaster Kit](https://kenney.nl/assets/blaster-kit), and the fort
panels wear [Prototype Textures](https://kenney.nl/assets/prototype-textures)
and [Retro Textures · Fantasy](https://kenney.nl/assets/retro-textures-fantasy)
with [Splat Pack](https://kenney.nl/assets/splat-pack) team marks.
