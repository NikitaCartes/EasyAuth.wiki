# IP limits

EasyAuth can limit how many accounts register or play from one IP address. The limits act against
bot floods and alt floods. The `ip-limit` block of `extended.conf` holds the configuration. The
whole block is **disabled by default**.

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

| Option                           | Default                  | Description                                                                                                    |
|----------------------------------|--------------------------|------------------------------------------------------------------------------------------------------------------|
| `enabled`                        | `false`                  | Enable the IP limits.                                                                                             |
| `max-accounts-per-ip`            | `2`                      | Maximum registered accounts for one IP. `-1` = no limit.                                                          |
| `block-excess-registration`      | `true`                   | Block a registration above the limit. With `false`, EasyAuth accepts the registration and notifies the admins.     |
| `notify-admins`                  | `true`                   | Notify the online admins (op 3 or higher) when an IP tries to exceed a limit.                                     |
| `exempt-ips`                     | `127.0.0.1`, `localhost` | The IPs that the limits do not apply to.                                                                          |
| `cache-expiry-seconds`           | `300`                    | How long EasyAuth caches the account count of one IP. A lower value is more accurate and makes more database queries. |
| `max-concurrent-sessions-per-ip` | `-1`                     | Maximum players online at the same time from one IP, checked at join. `-1` = no limit.                            |
| `exempt-online-players`          | `false`                  | Exempt a premium ([online](AutoLogin-Mojang-accounts)) player from the concurrent-session limit.                   |
| `max-login-attempts-per-minute`  | `10`                     | Maximum login attempts for one IP in one minute, against brute force. `0` disables the rate limit.                |

### Behavior

* A registered player can always log in, even above the account limit. The account limit applies
  only to a **new registration**.
* EasyAuth checks the concurrent-session limit (`max-concurrent-sessions-per-ip`) when a player
  joins.
* The login rate limit (`max-login-attempts-per-minute`) counts a `/login` attempt and a
  [companion-mod](EasyAuth-Client) packet login in the same counter. The counter lives in memory,
  so a restart clears the counter, and a successful login resets the counter.
* Every limit on this page needs `enabled=true`.
* An admin gets a chat notification when an IP reaches a limit.
