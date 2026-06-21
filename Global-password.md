# Global password

You can lock the server behind a single shared password. Two settings in `main.conf` control it:

1. `enable-global-password`
2. `single-use-global-password`

| `enable-global-password` | `single-use-global-password` | Behaviour                                                                                                               |
|--------------------------|------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| `true`                   | `true`                       | The global password is only used **for registration**. After registering, each player logs in with their own password.  |
| `true`                   | `false`                      | Registration is disabled. Everyone logs in with the global password (or a password set by an admin via `/auth update`). |
| `false`                  | _(any)_                      | Normal registration/login; the global password is not used.                                                             |

### Setting it

```
/auth setGlobalPassword <password> [singleUse]
```

* `<password>` — the global password (stored hashed in `technical.conf`).
* `[singleUse]` — optional boolean; sets `single-use-global-password` at the same time.

This command enables `enable-global-password` and reloads the config. Changing
`single-use-global-password` requires a **server restart** to fully apply (it changes which
commands are registered).
