Canyon Run
A race map for Half Grip, made with Half Grip MapKit.

To play it you need, in the game's BepInEx/HalfGripMods folder:
  MapKit/        (https://github.com/dufsao189/HalfGripMapKit/releases/latest, 1.0.1 or newer, once)
  CanyonRun/     (this folder)
It turns up on the run map like the game's own tracks. To try it straight away, set
  TestMode = canyonrun
in BepInEx/config/halfgrip.mapkit.cfg (MapKit's settings): every race is then on this map. Empty it again
for normal runs. The game also makes a halfgrip.canyonrun.cfg for the map itself: that one stays empty, maps
have no settings of their own.

src/Custom.cs is the map's own script: it spins the tower in the middle of the circuit.
To change the map: open map.json (or this whole folder, zipped) in the editor,
https://dufsao189.github.io/HalfGripMapKit/editor/
