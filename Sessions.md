# Sessions

Logging in on every join is tedious, so EasyAuth remembers a player for a while. When a player
joins, the mod compares their current IP with the last IP they logged in from — if it matches and
the session hasn't expired, they are authenticated automatically.

## Server default

Set the session length in `main.conf`:

```hocon
session-timeout=86400   # seconds (24 hours)
```

Set it to `-1` to disable sessions completely (always require a fresh login).

## Per-player session length

Players can shorten their own session with:

```
/account session <seconds>
```

* `0` — follow the server default.
* `-1` — never keep a session; always require a fresh login.
* A positive value is **clamped to the server default**, so a player can only make their session
  *shorter* than the admin's policy, never longer.

Run `/account session` with no argument to see the current value. On 1.21.6+ this is also exposed
in the account settings [Dialog](Dialogs).

## Loopback addresses

With `disable-session-for-loopback=true` (`extended.conf`, default), sessions never auto-login a
player whose connecting IP is loopback (`127.x.x.x` / `::1`). Behind a reverse proxy that does not
forward the real IP (e.g. FRP) **everyone** arrives from `127.0.0.1`, so without this guard anyone
could ride someone else's session. Only set it to `false` if your proxy forwards real IPs.

## "Remember me" tokens (client companion)

IP sessions are not the only way to skip the password: players with the
[EasyAuth Client companion](EasyAuth-Client) get a rotating **session token** instead. Unlike an
IP session it survives IP changes, is bound to the client's stored secret rather than the network,
and is revoked when the password changes. Controlled by the
[`client-mod` options](Config#easyauth-client-companion-client-mod) in `extended.conf`.

The video below shows sessions in action:

[[img/session_showcase.gif|Cannot load gif.]]
