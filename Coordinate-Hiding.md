# Coordinate hiding (temporary teleport to spawn)

To stop base/coordinate leaking, EasyAuth can teleport players to a fixed spawn point while they
log in, then return them to their real position once authenticated.

Enable it in `main.conf`:

```hocon
hide-player-coords=true
```

The teleport target is stored in `world-spawn` and is easiest to set with a command:

* `/auth setSpawn` — use your current position.
* `/auth setSpawn <dimension> <x> <y> <z> [<yaw> <pitch>]` — set explicit coordinates, where
  `<dimension>` is e.g. `minecraft:overworld`.

Running `/auth setSpawn` also flips `hide-player-coords` to `true` automatically.

The video below shows the example:

[[img/coordinate_hiding.gif|Cannot load gif.]]
