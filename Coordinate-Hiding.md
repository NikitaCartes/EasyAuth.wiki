# Coordinate hiding (temporary teleport to spawn)

To stop base or coordinate leaks, EasyAuth can teleport players to a fixed spawn point while they
log in, then return them to their real position once authenticated.

Enable it in `main.conf`:

```hocon
hide-player-coords=true
```

EasyAuth stores the teleport target in `world-spawn`. Set it with a command:

* `/auth setSpawn`: use your current position.
* `/auth setSpawn <dimension> <x> <y> <z> [<yaw> <pitch>]`: set explicit coordinates, where
  `<dimension>` is e.g. `minecraft:overworld`.

Running `/auth setSpawn` also sets `hide-player-coords` to `true`.

The video below shows an example:

[[img/coordinate_hiding.gif|Cannot load gif.]]
