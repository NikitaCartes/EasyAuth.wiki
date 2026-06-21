# IP limits

EasyAuth can restrict how many accounts register or play from the same IP address — useful
against bot/alt floods. It is configured in the `ip-limit` block of `extended.conf` and is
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
}
```

| Option                           | Default                  | Description                                                                                      |
|----------------------------------|--------------------------|--------------------------------------------------------------------------------------------------|
| `enabled`                        | `false`                  | Turn the IP limit on.                                                                            |
| `max-accounts-per-ip`            | `2`                      | Max registered accounts allowed per IP. `-1` = no limit.                                         |
| `block-excess-registration`      | `true`                   | Block registrations over the limit. If `false`, registration is allowed but admins are notified. |
| `notify-admins`                  | `true`                   | Notify online admins (op ≥ 3) when an IP tries to exceed the limit.                              |
| `exempt-ips`                     | `127.0.0.1`, `localhost` | IPs that are never limited.                                                                      |
| `cache-expiry-seconds`           | `300`                    | How long account counts per IP are cached. Lower = more accurate, more DB queries.               |
| `max-concurrent-sessions-per-ip` | `-1`                     | Max simultaneous online players from one IP, checked at join. `-1` = no limit.                   |
| `exempt-online-players`          | `false`                  | Exempt premium ([online](AutoLogin-Mojang-accounts)) players from the concurrent-session limit.  |

### Behaviour

* Already-registered players can always log in, even if the limit is now exceeded — the account
  limit only applies to **new registrations**.
* The concurrent-session limit (`max-concurrent-sessions-per-ip`) is checked when a player joins.
* Admins receive a chat notification when an IP hits the limit.
