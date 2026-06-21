# Running behind a proxy

If your server sits behind a proxy (Velocity, BungeeCord…) that already authenticates players,
you usually don't want EasyAuth asking them to log in again. The `skip-all-auth-checks` option in
`extended.conf` disables EasyAuth's authentication enforcement:

```hocon
skip-all-auth-checks=false
skip-all-auth-checks-not-for-registered-players=true
skip-all-auth-checks-not-for-operators=true
```

| Option                                            | Default  | Description                                                                |
|---------------------------------------------------|----------|----------------------------------------------------------------------------|
| `skip-all-auth-checks`                            | `false`  | Skip authentication for everyone. Intended for proxy-authenticated setups. |
| `skip-all-auth-checks-not-for-registered-players` | `true`   | Even when skipping, players who have registered must still log in.         |
| `skip-all-auth-checks-not-for-operators`          | `true`   | Even when skipping, operators (op ≥ 2) must still log in.                  |

### Notes

* With `skip-all-auth-checks=true`, a player who can skip cannot `unregister` or `logout` (there's
  nothing to log out of).
* Configure your proxy with proper player-info forwarding so the backend server sees the real
  online UUID; otherwise [AutoLogin](AutoLogin-Mojang-accounts) and UUID-based features won't line
  up.
* The two `…-not-for-…` exceptions let you keep a normal login flow for registered users and
  admins while skipping it for everyone else.
