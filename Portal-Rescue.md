# Portal rescue

When a player logs out inside a nether portal, or gets kicked from inside a nether portal, the
next login can start a teleport loop. EasyAuth detects the loop and moves the player away from
the portal.

Enable or disable the rescue in `extended.conf`:

```hocon
try-portal-rescue=true
```

The default is `true`.

The video below shows an example:

[[img/portal_rescue.gif|Cannot load gif.]]
