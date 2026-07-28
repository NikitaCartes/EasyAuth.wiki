# IP limits

EasyAuth can restrict how many accounts register or play from the same IP address, useful
against bot and alt floods. Configure it in the `ip-limit` block of `extended.conf`. It is
**disabled by default**.

```hocon
ip-limit {
    enabled=false
    max-accounts-per-ip=2
    block-excess-registration=true
    notify-admins=true
    exempt-ips=["127.0.0.1", "localhost"]
    cache-expiry-seconds=300
    max-concurrent-sessions-per-ip=-1
    exempt-online-players=false
    max-login-attempts-per-minute=10
}
```

| Option                           | Default                  | Description                                                                                 |
|----------------------------------|--------------------------|---------------------------------------------------------------------------------------------|
| `enabled`                        | `false`                  | Turn the IP limit on.                                                                        |
| `max-accounts-per-ip`            | `2`                      | Max registered accounts allowed per IP. `-1` = no limit.                                     |
| `block-excess-registration`      | `true`                   | Block registrations over the limit. If `false`, allow them but notify admins.               |
| `notify-admins`                  | `true`                   | Notify online admins (op ≥ 3) when an IP tries to exceed the limit.                          |
| `exempt-ips`                     | `127.0.0.1`, `localhost` | IPs exempt from the limits.                                                                  |
| `cache-expiry-seconds`           | `300`                    | How long EasyAuth caches account counts per IP. Lower = more accurate, more DB queries.      |
| `max-concurrent-sessions-per-ip` | `-1`                     | Max simultaneous online players from one IP, checked at join. `-1` = no limit.               |
| `exempt-online-players`          | `false`                  | Exempt premium ([online](AutoLogin-Mojang-accounts)) players from the concurrent-session limit. |
| `max-login-attempts-per-minute`  | `10`                     | Max login attempts per IP per minute (brute-force protection). `0` disables the rate limit.  |

### Behaviour

* Already-registered players can always log in, even if the limit is now exceeded. The account
  limit applies only to **new registrations**.
* EasyAuth checks the concurrent-session limit (`max-concurrent-sessions-per-ip`) when a player joins.
* The login rate limit (`max-login-attempts-per-minute`) counts `/login` attempts and
  [companion-mod](EasyAuth-Client) packet logins alike. The counter is in-memory (a restart clears
  it), and a successful login resets it. Like the rest of this page, it requires `enabled=true`.
* Admins receive a chat notification when an IP reaches the limit.
