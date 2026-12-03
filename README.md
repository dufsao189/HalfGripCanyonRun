# Half Grip: Canyon Run

<img src="CanyonRun/icon.png" width="96" align="right" alt="Canyon Run icon">

A race map for **Half Grip Demo**, made with **[Half Grip MapKit](https://github.com/dufsao189/HalfGripMapKit)**, the
browser map editor. It's here to race, and as a starting point if you want to make your own, including a map with its own code.

A 2.5 km road through a rust-red desert in an ash storm. Walls run both sides the whole way round. The road climbs from the canyon
floor to 36 m on pillars and back down, through bends banked up to 14°, past boulder fields inside and out. In the middle of the
circuit, a tower with a glowing blade turns slowly overhead.

![Canyon Run](docs/overview.png)

![On the high road](docs/road.png)

The map joins the run map's pool alongside the game's own tracks, with AI rivals, laps and time objectives. Five bots start with you
on a staggered grid.

### The script

Canyon Run is also the example of a map with code. `CanyonRun/src/Custom.cs` finds every object named `Spinner…` and turns it at
`spinSpeed` degrees a second, from the map's custom data (`{ "spinSpeed": 30 }`). HalfGripTools compiles it when the game starts,
and MapKit calls it once the map is built. See [Scripting](https://github.com/dufsao189/HalfGripMapKit/blob/main/docs/SCRIPTING.md)
for what a map's code can do.

## Install

You need [BepInEx 5](https://github.com/BepInEx/BepInEx) and [HalfGripTools](https://github.com/4l3x4nd3r0/HalfGripTools) 1.0.6 or
newer. The [HalfGripMods installer](https://github.com/4l3x4nd3r0/HalfGripMods) sets both up for you. This map also needs
**[MapKit](https://github.com/dufsao189/HalfGripMapKit/releases/latest) 1.0.1 or newer**, which builds MapKit maps in the game.

1. Download `MapKit.zip` from the [MapKit releases](https://github.com/dufsao189/HalfGripMapKit/releases/latest) and unzip it into
   `BepInEx/HalfGripMods/` in the game folder (once, for every MapKit map).
2. Download `CanyonRun-<version>.zip` from the **[Releases page](https://github.com/dufsao189/HalfGripCanyonRun/releases/latest)**
   and unzip it next to it, so you end up with `BepInEx/HalfGripMods/CanyonRun/mod.json`.

HalfGripTools compiles MapKit and the map's script the next time the game starts.

To remove the map, delete the `CanyonRun` folder, or switch it off in the game's mod manager.

### Playing it straight away

Canyon Run turns up on the run map like any other track. To race it now, set `TestMode = canyonrun` in
`BepInEx/config/halfgrip.mapkit.cfg`: every race is then on this map. Empty it again for normal runs. (The game also writes a
`halfgrip.canyonrun.cfg`; it stays empty, because maps have no settings of their own.)

## Make your own

Open the editor at **https://dufsao189.github.io/HalfGripMapKit/editor/** and pick *Canyon run* from the Examples menu: it comes
with this script in the Code tab. Or start from scratch. Export gives you a mod folder like this one.

Feedback on the editor is very welcome: what was easy, what was confusing, what you'd like it to do. Open an issue on
[Half Grip MapKit](https://github.com/dufsao189/HalfGripMapKit/issues) or say so on the Discord.

## Licence

MIT, see [LICENSE](LICENSE). Half Grip is not mine: this is a fan-made map, not made or endorsed by the game's developers.
