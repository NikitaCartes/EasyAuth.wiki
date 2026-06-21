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

The video below shows sessions in action:

[[img/session_showcase.gif|Cannot load gif.]]
