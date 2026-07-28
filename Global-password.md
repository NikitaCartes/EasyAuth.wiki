# Global password

You can lock the server behind a single shared password. Two settings in `main.conf` control it:

1. `enable-global-password`
2. `single-use-global-password`

| `enable-global-password` | `single-use-global-password` | Behaviour                                                                                                    |
|--------------------------|------------------------------|-------------------------------------------------------------------------------------------------------------|
| `true`                   | `true`                       | Players use the global password only **to register**. After that, each logs in with their own password.     |
| `true`                   | `false`                      | No registration. Everyone logs in with the global password (or a password an admin sets via `/auth update`).|
| `false`                  | _(any)_                      | Normal registration and login. EasyAuth ignores the global password.                                        |

### Setting it

```
/auth setGlobalPassword <password> [singleUse]
```

* `<password>`: the global password (stored hashed in `technical.conf`).
* `[singleUse]`: optional boolean, sets `single-use-global-password` at the same time.

This command enables `enable-global-password` and reloads the config. Changing
`single-use-global-password` requires a **server restart** to fully apply (it changes which
commands are registered).

### Premium players

By default premium ([online-account](AutoLogin-Mojang-accounts)) players auto-login and never see
the global password. Set `require-registration-for-premium=true` (`extended.conf`) to make them
register once with the global password too. After that one-time registration they auto-login as
usual. Useful when the global password controls who may join and premium players should not bypass it.
