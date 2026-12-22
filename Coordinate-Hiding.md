# Temporary teleport to spawn on join

Since `1.4.2`, the mod can hide the original coordinates of players. This prevents leaks of coordinates and bases.

The option `spawnOnJoin` in the config enables or disables this feature.

To set the spawn point where the server **temporarily** teleports unauthenticated players, use the command
`/auth setSpawn <dimension id> <x> <y> <z>`, where `dimension id` is, for example, `minecraft:overworld`.

To set the spawn point without coordinates, stand at the point and use `/auth setSpawn`. The command takes the current location.


The video below shows an example.

[[img/coordinate_hiding.gif|Cannot load gif.]]