# Spawn on join

Starting from `1.4.2`, mod supports hiding players' original coordinates, to prevent coordinate / base leaking. The feature can be enabled / disabled in config, under the name `spawnOnJoin`.
To set the spawn point, where de-authenticated users will be teleported to (temporarily), you can use command
`/auth setSpawn <dimension id> <x> <y> <z>` or just stand on the spawnpoint and use `/auth setSpawn`, which will set it to your current location.

Overworld has dimension id of `0`, nether `-1` and the end `1`. If you want to use other dimensions, added by mods, you need to check their id.

The video below is showing the example

[[img/coordinate_hiding.gif|Cannot load gif.]]