# Coordinate hiding (temporary teleport to spawn)

EasyAuth can hide the real position of a player during the login. EasyAuth teleports the player to
a fixed spawn point, then returns the player to the real position after the authentication. Base
locations and coordinates stay secret.

Enable coordinate hiding in `main.conf`:

```hocon
hide-player-coords=true
```

EasyAuth stores the teleport target in `world-spawn`. Set the target with a command:

* `/auth setSpawn`: Use the current position of the sender
* `/auth setSpawn <dimension> <x> <y> <z> [<yaw> <pitch>]`: Use explicit coordinates, where
  `<dimension>` is a dimension id such as `minecraft:overworld`

`/auth setSpawn` also sets `hide-player-coords` to `true`.

The video below shows an example:

[[img/coordinate_hiding.gif|Cannot load gif.]]
