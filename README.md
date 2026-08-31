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

## The two cities

Three modes, two cities, and which city you get is part of what the mode is —
a capture map has to be mirrored or the two halves are not the same problem,
and a free-for-all map must not be, or half of it is the other half learned
twice.

Both are **generated from a seed** rather than drawn by hand, and the overheads
below are that happening: each one is the same city built from six different
numbers, a second apart. Which buildings go up, how the blocks are painted, and
the trees, planters and parked clutter between them are all dealt from the
number. What never moves is the shape of the place — where the flags are, and
how many ways there are between them — because that is the map, and the rest is
the furniture.

### Capture the flag

| | |
|---|---|
| ![The civic city rebuilt from six different seeds, one a second: the two flag roundabouts stay put while every block between them changes](media/city-civic-seeds.gif) | ![Street level beside a flag on its roundabout, with a side road running past it](media/city-civic-flag.png) |

A junction every few modules, and a flag sitting on a roundabout at each end.
That is the whole design: a wall built across a street is something an attacker
goes **around** rather than a gate across the only way in, so the way to the
enemy flag is a choice of routes rather than one long exposed run. Fortifying
here buys time and angles instead of a door.

### Free for all, and the siege — one city, shared

| | |
|---|---|
| ![The open city rebuilt from six different seeds, one a second: the grid holds while the blocks, the parks and the paintwork are all redealt](media/city-open-seeds.gif) | ![Street level at a junction, a parked van in the foreground and towers at the end of the avenue](media/city-open-street.png) |

No ends, no objective and nothing to defend, so the map is not mirrored and does
not need to be — the question it has to answer is whether you can be seen
coming. The same city holds the zombie siege, where the thing walking up the
avenue is not another player.

## The siege

The third mode is co-op, and it is the one that does not look like the other
two. There is no enemy team — there is a wall you built, a street, and a wave
that walks up it every night.

The day is the lull: the sun is up, the counters are open, and you spend it
putting panels across the road and deciding where the door goes. Then the light
goes and the wave arrives, and the fort stops being an arrangement of panels
and becomes the only thing between you and the street.

| | |
|---|---|
| ![Two players posted behind a finished fort wall with a doorway between its two segments, in daylight](media/fort.gif) | **The fort, in the lull.** A wall with no way through it is a wall you cannot get out of either, so a fort here is two segments and a door. Nothing is attacking it yet, which is the only time that is true. |
| ![A player sprinting away down a dark street with three undead closing from behind the camera](media/chased.gif) | **Being chased.** They do not shoot and they do not stop. The three kinds are not reskins — a skeleton is quicker and dies sooner, a vampire is slower and hits nearly twice as hard — and they are drawn at different sizes so you can tell which is coming. |
| ![Two players firing from the pavement at five undead coming up the street toward a broken wall](media/horde.gif) | **Holding the line.** The wave arrives all at once rather than in a queue. Killing four and letting the fifth through is not holding anything, which is why the line pays more than the bodies in it. |
| ![Two undead chewing through the bottom course of a fort wall, the panels burnt nearly black](media/gnaw.gif) | **They eat the wall.** Anything that cannot reach you goes through what is between you instead. Panels darken toward soot as they go, so you can read a wall that is nearly through from across the map — and repair it before it is. |

## Gold, and what it buys

Every night is also a shopping trip, and this is the loop the whole mode turns
on: the city is full of containers, the containers are full of gold, and the
gold is three doors down being turned into ammunition.

| | |
|---|---|
| ![A lit market stall with a parasol in a dark street, a trader behind the counter and a player stood at it](media/market.gif) | **The counters stay open at night.** Guns are a daylight trade, but ammunition is what the night is *about* — a shutter across the only place to buy rounds turns a wave into a countdown you cannot act on. Prices go up after dark. What changes is that the stall becomes the lit thing in a dark street: a landmark you can run at. |
| ![A player opening a gold container on one side of a junction while another buys at a lit stall opposite](media/scavenge.gif) | **Crack a container, spend it across the road.** Containers are colour-coded by what is in them — green, purple, gold — so the choice of which one to open is made from across the street, while something is walking toward you. Holding one open takes time you may not have. |

## The cast

![Twenty-four playable characters, each vaulting the same fort wall at the same instant](media/roster.gif)

Twenty-four bodies, every one of them doing the same vault at the same instant
so they can actually be compared. Pick one in the lobby; it is cosmetic, and
the hitbox is the same whichever you wear.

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
