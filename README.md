# Godot Game CTF — downloads

A first-person shooter where you build the cover you fight behind. Every mode
hands you a gravity gun and a handful of panels; what differs is who turns up
to take the wall apart.

![A fort wall with a gap cut in it, a rifle raised on the other side](media/assault.gif)

**[Download the latest release](../../releases/latest)**

- **Windows** — unzip, run `GodotGameCtf.exe`. SmartScreen will warn that the
  build is unsigned: *More info → Run anyway*. The warning is about the missing
  signature, not about anything found in the file.
- **Linux** — unzip, `chmod +x GodotGameCtf.x86_64`, run it.

There is a **HOW TO PLAY** tab on the front door with the controls and the
building keys on it. The same text ships as `README.txt` beside the binary if
you would rather read it before you launch.

## Three modes

The host picks one on the front door. All three are played on a city generated
from a seed, and all three give every player the same gravity gun.

| | |
|---|---|
| **Capture the flag** | Two teams, separated by a divider while they build. Ten minutes for the first build phase, four for each one after it, ten minutes of combat between them, four cycles or 1,000 points. Touching the enemy flag scores 1; getting it home scores 100. |
| **Free for all** | Ten minutes or 25 frags, whichever lands first. A kill is worth 1 and killing yourself costs 1. The host can fill the map with 3, 5 or 9 bots, so this one is worth playing on your own. |
| **Zombie siege** | Co-op, and it does not end — there is no final wave, only the one you did not hold. Day is for trading and building, night is for the wave. Dying puts you down rather than back at a spawn, and picking someone up costs 250 gold times the wave number. |

## The fort

The mechanic all three share. You carry a gravity gun and a budget of five
panels — enough for a doorway, or a window, or the one gap a street comes
through, and not enough for a wall and a roof and a second wall.

`F` mints a panel and you carry it. Holding left click tips it, and it snaps to
the angles a fort is actually made of — flat, 30, 45, 60 and upright — with the
readout telling you whether the face you just made is walkable. `R` freezes it
in place.

Freezing is instant during a build phase and takes **five seconds of standing
there** once combat starts. The same five-second hold is how you cut into
somebody else's wall, which is the only way through one — panels cannot be
damaged at all while a build clock is running, and once it stops, the cost of
getting through is time spent in the open in front of it.

| | |
|---|---|
| ![Two players placing panels at a crossing during a build phase](media/build.gif) | **Build.** Panels come off the budget, tip to an angle, and freeze instantly. Nothing can hurt them until the clock stops. |
| ![Two players either side of a fort wall, one firing through a gap](media/standoff.gif) | **Fight.** The shutter comes down and the wall stops being immune. Through it, over it, or five seconds stood in front of it. |
| ![A rocket detonating at a player's feet, throwing them onto a shop roof](media/rocket.gif) | **Over it.** A rocket at your own feet takes about a third of the blast you would have dealt someone else, and buys a roof. Height is a route the fort was probably not built against. |

There are five weapons — pistol, blaster, repeater, sniper and rocket. The
sniper has a scope at 4× that slows your aim to match.

## The two cities

Both cities are **generated from a seed** rather than drawn by hand. The GIFs
below are that happening: the same city built from six different numbers, one a
second. Which buildings go up, how the blocks are painted, and the trees,
planters and parked clutter between them are all dealt from the number. What
never moves is the shape of the place — where the flags are and how many ways
there are between them — because that is the map, and the rest is furniture.

Which city you get is part of what the mode is. A capture map has to be
mirrored or the two halves are not the same problem; a free-for-all map must
not be, or half of it is the other half learned twice.

### Civic — capture the flag

| | |
|---|---|
| ![The civic city rebuilt from six different seeds, one a second: the two flag roundabouts stay put while every block between them changes](media/city-civic-seeds.gif) | ![Street level beside a flag on its roundabout, with a side road running past it](media/city-civic-flag.png) |

A junction every few modules, with a flag on a roundabout at each end. That is
the whole design: a wall built across a street is something an attacker goes
**around** rather than a gate across the only way in, so the route to the enemy
flag is a choice rather than one long exposed run. Fortifying here buys time
and angles instead of a door.

### Open — free for all, and the siege

| | |
|---|---|
| ![The open city rebuilt from six different seeds, one a second: the grid holds while the blocks, the parks and the paintwork are all redealt](media/city-open-seeds.gif) | ![Street level at a junction, a parked van in the foreground and towers at the end of the avenue](media/city-open-street.png) |

No ends and no objective, so it is not mirrored and does not need to be — the
question it has to answer is whether you can be seen coming. The same city
holds the siege, where the thing walking up the avenue is not another player.

## The siege

The mode that does not look like the other two. There is no enemy team, no
score limit and no last wave. There is a wall you built, a street, and
something that walks up it every night.

The day is the lull: the sun is up, the counters are open, and you spend it
putting panels across the road and deciding where the door goes. Then the light
goes and the wave arrives.

The first wave is four; each one after it is three more. Killing one pays 25
gold and holding a whole wave pays 150 — so the wall matters more than the
bodies in front of it.

| | |
|---|---|
| ![A fort wall in two segments with a doorway between them, in daylight](media/fort.gif) | **The fort, in the lull.** A wall with no way through it is a wall you cannot get out of either, so a fort here is two segments and a door. |
| ![A dark street with three undead closing in from behind the camera](media/chased.gif) | **Being chased.** They do not shoot and they do not stop. The three kinds are not reskins: a skeleton is about a third faster and dies in roughly half the shots, a vampire is slower and bites nearly twice as hard. They are drawn at different sizes so you can tell which is coming. |
| ![Five undead coming up the street toward a broken wall, two players firing from the pavement](media/horde.gif) | **Holding the line.** The wave arrives at once rather than in a queue. Killing four and letting the fifth through is not holding anything. |
| ![Two undead chewing the bottom course of a fort wall, the panels burnt nearly black](media/gnaw.gif) | **They eat the wall.** Anything that cannot reach you goes through what is between you instead. Panels darken toward soot as they go, so a wall that is nearly through can be read from across the map — and repaired before it is. In this mode a panel that is destroyed does not come back off your budget. |

### Gold, counters and crates

The loop the mode turns on: the city is full of containers, the containers pay
out, and the counters three doors down turn that into ammunition and more wall.

The map stands five counters. Four of them sell guns — the pistol always has a
seller and the other three are dealt from the map seed, so with five guns in
the game, one weapon every match has no counter at all and is only ever
something you find. The fifth counter sells panels, five at a time.

**Gun counters shut at nightfall. Ammunition and panels do not** — they stay
open at a 1.6× markup. A shutter across the only place to buy rounds would turn
a wave into a countdown you cannot act on, so the price goes up instead of the
door coming down.

| | |
|---|---|
| ![A lit market stall with a parasol in a dark street, a trader behind the counter](media/market.gif) | **The counters stay open at night.** What changes after dark is the price, and that the stall becomes the lit thing in a dark street. |
| ![A gold container being opened on one side of a junction, a lit stall opposite](media/scavenge.gif) | **Crack a container, spend it across the road.** Crates come in three tiers — green about 58% of the time, purple 30%, gold 12% — and carry gold, ammunition, and sometimes a gun. They are colour-coded so the choice of which to open is made from across the street, while something is walking toward you. Each one opens once, and holding it open takes time you may not have. |

## The cast

![Twenty-four playable bodies, each vaulting the same fort wall at the same instant](media/roster.gif)

Twenty-four bodies, every one doing the same vault at the same instant so they
can actually be compared. Pick one on the front door. It is cosmetic only —
same height, same hitbox, nothing locked and nothing bought.

## Playing together

**PLAY ALONE** needs no network at all. In a free-for-all it fills the city
with bots, so it is a real match rather than a walk around.

Everything else goes over **Steam**, and only over Steam: both of you need it
running and signed in. Valve's relay punches NAT and carries the session when
it cannot, so it works from a sofa in another country with nothing forwarded
and nothing installed beyond Steam itself. No address to type, no port to open.

One of you presses **HOST A SESSION**, then **INVITE A FRIEND**, then **INVITE**
beside a name. It arrives as an ordinary Steam invitation, works whether or not
they have the game open, and accepting it drops them into the session.

It works from the other end too. **STEAM FRIENDS** puts a **JOIN** button beside
anyone hosting right now, and **OPEN SESSIONS** lists everyone else playing,
friend or not. If you would rather read a number out, your Steam ID sits at the
bottom of the front door and the **STEAM ID** box takes it.

**You can join a match that has already started.** The browser marks those rows
`LIVE` so you know whether you are walking into a lobby or a firefight, and an
invitation works either way — you arrive in the match, with the fort and
everybody else's body already there, and get put on whichever team is short.

Without Steam, the session controls are greyed rather than hidden, and the line
where your Steam ID would be says what is wrong instead.

## Known limits

- **Both of you need the same version.** The map is generated from a seed, so
  two builds that disagree about the generator build different cities from the
  same number. A session refuses a peer on another version and names both.
  Every row in OPEN SESSIONS shows the host's build, highlighted when it is not
  yours, and the button reads `NEEDS <version>` instead of `JOIN`.
- **Steam is the only way to play together.** No LAN, no direct IP. Without
  Steam you get PLAY ALONE.
- Movement is authored by each client, so play with people you trust.
- Builds are unsigned; some antivirus software false-positives Godot exports.

## About the clips

The GIFs on this page are **composed scenes, not recorded matches** — the same
diorama the menu plays behind itself. Everything in them is the game's own: the
panels are the block's real texture and team paint, the guns are the weapon
models off the same rack a player carries, the rack is however many weapons the
game currently ships. They are arranged rather than played, and they are here
because a still of a generated city asks you to take the word "city" on faith.

---

This repository holds **downloads only**. The game's source is kept elsewhere.
Engine is [Godot](https://godotengine.org) 4.6 (MIT).

Every model, texture and sound in the clips above is by
**[Kenney](https://kenney.nl/assets)**, released **CC0 1.0** — free for anything,
no attribution required. The city is
[City Kit · Roads](https://kenney.nl/assets/city-kit-roads) and
[City Kit · Commercial](https://kenney.nl/assets/city-kit-commercial), the
characters are [Mini Characters](https://kenney.nl/assets/mini-characters) and
[Blocky Characters](https://kenney.nl/assets/blocky-characters), the undead are
the [Graveyard Kit](https://kenney.nl/assets/graveyard-kit), the guns are the
[Blaster Kit](https://kenney.nl/assets/blaster-kit), and the fort panels wear
[Prototype Textures](https://kenney.nl/assets/prototype-textures) and
[Retro Textures · Fantasy](https://kenney.nl/assets/retro-textures-fantasy)
with [Splat Pack](https://kenney.nl/assets/splat-pack) team marks.
