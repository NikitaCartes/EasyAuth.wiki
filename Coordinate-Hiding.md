# Temporary teleport to spawn on join

Starting from `1.4.2`, mod supports hiding players' original coordinates, to prevent coordinate / base leaking.

The feature can be enabled / disabled in config, under the name `hide-player-coords` in `main.conf`.

To set the spawn point, where de-authenticated users will be teleported to (**temporarily**), you can use command
`/auth setSpawn <dimension id> <x> <y> <z> [<yaw> <pitch>]`, where `dimension id` is e.g. `minecraft:overworld`.
The command writes the location to `world-spawn` in `main.conf`.

If you do not want to type in coordinates, you can just stand on the spawn point and use `/auth setSpawn`, which will set it to your current location.


The video below is showing the example

[[img/coordinate_hiding.gif|Cannot load gif.]]