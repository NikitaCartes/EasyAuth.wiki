# Sessions

A session lets a player skip the password on a later join. When a player joins, EasyAuth compares
the current IP with the IP of the last login. When the two IPs match, and the session has not
expired, EasyAuth authenticates the player automatically.

## Server default

Set the session length in `main.conf`:

```hocon
session-timeout=86400   # seconds (24 hours)
```

Set `session-timeout` to `-1` to disable sessions. Every join then needs a fresh login.

## Per-player session length

A player sets a personal session length with:

```
/account session <seconds>
```

* `0`: Follow the server default
* `-1`: Keep no session, always require a fresh login
* A positive value: EasyAuth **clamps the value to the server default**

The clamp lets a player make the personal session shorter than the policy of the admin, never
longer.

`/account session` without an argument shows the current value. On 1.21.6 and newer, the account
settings [Dialog](Dialogs) also shows the value.

## Loopback addresses

`disable-session-for-loopback=true` (`extended.conf`, the default) stops the automatic login of a
player whose connecting IP is a loopback address (`127.x.x.x` or `::1`).

A reverse proxy that does not forward the real IP, FRP for example, makes **every** player arrive
from `127.0.0.1`. Without this guard, any player could use the session of another player. Only
when the proxy forwards real IPs, set the option to `false`.

## "Remember me" tokens (client companion)

A player with the [EasyAuth Client companion](EasyAuth-Client) gets a rotating **session token**.
The token differs from an IP session in three ways:

* The token survives an IP change
* The token belongs to the stored secret of the client, not to the network
* The token stops working after a password change

The [`client-mod` options](Config#easyauth-client-companion-client-mod) in `extended.conf` control
the token.

The video below shows an example:

[[img/session_showcase.gif|Cannot load gif.]]
