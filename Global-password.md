# Global password

A global password locks the server behind one shared password. Two settings in `main.conf` control
the global password:

1. `enable-global-password`
2. `single-use-global-password`

| `enable-global-password` | `single-use-global-password` | Behavior                                                                                                             |
|--------------------------|------------------------------|------------------------------------------------------------------------------------------------------------------------|
| `true`                   | `true`                       | Players use the global password only **to register**. Each player then logs in with a personal password.                |
| `true`                   | `false`                      | Registration is not possible. Every player logs in with the global password, or with a password from `/auth update`.    |
| `false`                  | _(any)_                      | Normal registration and login. EasyAuth ignores the global password.                                                    |

### Setting the global password

```
/auth setGlobalPassword <password> [singleUse]
```

* `<password>`: The global password. EasyAuth stores the hash in `technical.conf`
* `[singleUse]`: An optional boolean that also sets `single-use-global-password`

The command sets `enable-global-password` to `true` and reloads the config. A change of
`single-use-global-password` needs a **server restart**, because the option changes which commands
EasyAuth registers.

### Premium players

A premium ([online-account](AutoLogin-Mojang-accounts)) player logs in automatically and never
sees the global password. `require-registration-for-premium=true` (`extended.conf`) makes a
premium player register once with the global password. After that single registration, the player
logs in automatically again.

Set `require-registration-for-premium=true` when the global password decides who may join, and a
premium player must not bypass the decision.
