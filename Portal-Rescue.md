# Portal rescue

If a player logs out (or gets kicked) while standing inside a nether portal, they can get stuck
in a teleport loop on the next login. EasyAuth can detect this and move them out of it.

Enable or disable it in `extended.conf`:

```hocon
try-portal-rescue=true
```

(Default: `true`.)

The video below shows an example:

[[img/portal_rescue.gif|Cannot load gif.]]
