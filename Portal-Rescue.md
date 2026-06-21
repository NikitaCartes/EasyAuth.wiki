# Portal rescue

If a player logs out (or is kicked) while standing inside a nether portal, they can get stuck in
a teleport loop on the next login. EasyAuth can detect this and move them to safety.

Enable/disable it in `extended.conf`:

```hocon
try-portal-rescue=true
```

(Default: `true`.)

The video below shows the example:

[[img/portal_rescue.gif|Cannot load gif.]]
