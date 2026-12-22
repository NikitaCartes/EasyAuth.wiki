# Temporary teleport to spawn on join

Since `1.4.2`, the mod can hide the original coordinates of players. This prevents leaks of coordinates and bases.

The option `hide-player-coords` in `main.conf` enables or disables this feature.

To set the spawn point where the server **temporarily** teleports unauthenticated players, use the command
`/auth setSpawn <dimension id> <x> <y> <z> [<yaw> <pitch>]`, where `dimension id` is, for example, `minecraft:overworld`.
`<x> <y> <z>` is a block position. Without `<yaw> <pitch>`, the yaw is `90` and the pitch is `0`.
The command writes the location to `world-spawn` in `main.conf`, and sets `hide-player-coords` to `true`.

To set the spawn point without coordinates, stand at the point and use `/auth setSpawn`. The command takes the current location and rotation.


The video below shows an example.

[[img/coordinate_hiding.gif|Cannot load gif.]]
