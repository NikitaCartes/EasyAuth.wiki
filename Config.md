# Config files

EasyAuth stores its configuration in `config/EasyAuth/` as [HOCON](https://github.com/lightbend/config/blob/main/HOCON.md)
(`.conf`) files. Every option has an inline comment with a description. EasyAuth backs up an old
config to `config/EasyAuth/backup/` at every rewrite of a file.

| File               | Contents                                                                                       |
|--------------------|--------------------------------------------------------------------------------------------------|
| `main.conf`        | The most common settings                                                                          |
| `extended.conf`    | The less common settings                                                                          |
| `storage.conf`     | The [database](Databases) selection and credentials                                               |
| `dialogs.conf`     | The [Dialog window](Dialogs) settings (1.21.6 and newer)                                          |
| `proxy.conf`       | The [AuthMe proxy-bridge](Proxies) settings (`enabled`, `proxy-shared-secret`)                     |
| `translation.conf` | The [translation](Translations) overrides                                                         |
| `technical.conf`   | EasyAuth manages this file. **Do not edit it.** It holds the hashed global password and the detected-mod flags |

> **Key names use `kebab-case`** and match the names below exactly, for example
> `hide-player-coords`.

> This page covers the **server** configuration. The [client companion](EasyAuth-Client) keeps its
> own files in `config/easyauth-client/`, and its in-game screen configures them.

### Reloading

Reload the configs while the server runs:

* `/auth reload`: Reloads EasyAuth only
* `/reload`: Reloads the data packs **and** EasyAuth

A few options, marked below, take effect only after a full server restart.

---

## `main.conf`

| Option                         | Default            | Description                                                                                                                                       |
|--------------------------------|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `premium-auto-login`           | `true`             | An online (premium) player skips the authentication. Needs `online-mode=true` in `server.properties`. See [AutoLogin](AutoLogin-Mojang-accounts).       |
| `offline-by-default`           | `false`            | Treat every player as offline until the player runs `/account online`. Avoids "invalid session" errors.                                                 |
| `floodgate-auto-login`         | `true`             | A Bedrock ([Floodgate](Integrations)) player skips the authentication.                                                                                  |
| `session-timeout`              | `86400`            | The [session](Sessions) length in seconds, for the automatic login from the same IP. `-1` disables sessions.                                            |
| `max-login-tries`              | `3`                | Wrong-password attempts before a kick. `-1` = unlimited, which is a weak setting.                                                                      |
| `kick-timeout`                 | `60`               | Seconds before EasyAuth kicks an unauthenticated player.                                                                                                |
| `reset-login-attempts-timeout` | `120`              | Seconds that a player must wait after a kick for too many attempts.                                                                                    |
| `enable-global-password`       | `false`            | Force a [global password](Global-password). `/auth setGlobalPassword` normally sets this option.                                                        |
| `single-use-global-password`   | `false`            | With `true`, the global password is only for the registration. With `false`, the global password is for every login. See [Global password](Global-password). Restart required. |
| `hide-player-coords`           | `false`            | Teleport a joining player to a fixed spawn and hide the real coordinates. See [Coordinate hiding](Coordinate-Hiding).                                   |
| `vanish-until-auth`            | `true`             | Hide an unauthenticated player from the other players. Needs the [Vanish](Integrations) mod, Fabric only.                                               |
| `enable-otp`                   | `true`             | Let a player protect the account with [two-factor authentication](Two-Factor-Auth) (TOTP).                                                              |
| `world-spawn`                  | overworld `0 64 0` | The teleport target for a joining player with `hide-player-coords` active. `/auth setSpawn` sets the target.                                            |
| `debug`                        | `false`            | Write extra information to `debug.log`.                                                                                                                |
| `config-version`               | _(managed)_        | For the automatic config migration. Do not change it.                                                                                                  |

---

## `extended.conf`

### What an unauthenticated player may do

Every option defaults to `false` (blocked), except where noted:

| Option                     | Default | Allows without a login                                          |
|----------------------------|---------|-------------------------------------------------------------------|
| `allow-chat`               | `false` | Sending chat messages                                             |
| `allow-movement`           | `false` | Movement                                                          |
| `allow-block-interaction`  | `false` | Right-clicking a block (chest, door)                              |
| `allow-block-breaking`     | `false` | Breaking or punching a block                                      |
| `allow-entity-interaction` | `false` | Right-clicking an entity (villager)                               |
| `allow-entity-attacking`   | `false` | Attacking an entity                                               |
| `allow-item-dropping`      | `false` | Dropping an item                                                  |
| `allow-item-moving`        | `false` | Moving an item in the inventory                                   |
| `allow-item-using`         | `false` | Using an item (bow, food)                                         |
| `hide-inventory`           | `true`  | (inverse) Hides the inventory contents from the player            |
| `hide-chat`                | `true`  | (inverse) Hides the incoming chat from an unauthenticated player  |

### Commands and packets without a login

| Option                            | Default | Description                                                                                                             |
|-----------------------------------|---------|---------------------------------------------------------------------------------------------------------------------------|
| `allow-commands`                  | `false` | Allow **all** commands. `/login` and `/register` always work.                                                              |
| `allowed-commands`                | `[]`    | The commands that an unauthenticated player may run (prefix match).                                                        |
| `allow-custom-packets-for-non-op` | `false` | Process a custom payload packet or click-action packet from a non-op player.                                               |
| `allow-custom-packets`            | `false` | Process a custom packet from **all** players. Overrides the option above.                                                  |
| `allowed-custom-packets`          | `[]`    | The custom packet identifiers to accept, for example `voicechat:request_secret`. Set `debug` to `true` to see the declined identifiers. |
| `allow-all-packets`               | `false` | Process **all** packets. Overrides the two options above.                                                                  |

### Player state and protection

| Option                          | Default | Description                                                                                                    |
|---------------------------------|---------|------------------------------------------------------------------------------------------------------------------|
| `player-invulnerable`           | `true`  | The player takes no damage before the authentication.                                                             |
| `player-ignored`                | `true`  | Mobs ignore the player before the authentication.                                                                 |
| `teleportation-timeout-ms`      | `20`    | The minimum milliseconds between two teleport-back packets for one unauthenticated player. `0` disables the limit. |
| `try-portal-rescue`             | `true`  | Rescue a player who is stuck inside a portal at the login. See [Portal rescue](Portal-Rescue).                     |
| `prevent-another-location-kick` | `true`  | Stop the "logged in from another location" kick when a duplicate name joins.                                       |

### Passwords and usernames

| Option                               | Default                | Description                                                                 |
|--------------------------------------|------------------------|-------------------------------------------------------------------------------|
| `min-password-length`                | `4`                    | The minimum password length.                                                  |
| `max-password-length`                | `-1`                   | The maximum password length. `-1` = no limit.                                 |
| `username-regexp`                    | `^[a-zA-Z0-9_]{3,16}$` | The valid-username regex. See [Username restriction](Username-Restriction).   |
| `floodgate-bypass-regex`             | `true`                 | Let a Floodgate (Bedrock) player bypass the username regex.                   |
| `allow-case-insensitive-username`    | `false`                | Allow a join with a registered name in a different case.                      |
| `aliases.login` / `aliases.register` | `true` / `true`        | Enable the `/l` alias and the `/reg` alias.                                   |

### Online accounts and UUIDs

| Option                                          | Default | Description                                                                                                                      |
|-------------------------------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------|
| `forced-offline-uuid`                           | `false` | Rewrite the player UUIDs to the offline style. Only for a migration from an old offline server. Read the caution on [AutoLogin](AutoLogin-Mojang-accounts). |
| `prevent-offline-players-with-online-usernames` | `false` | Block an offline player who uses a name of a real Mojang account.                                                                   |
| `check-offline-players-with-online-usernames`   | `false` | Re-check the offline players against the Mojang API at every join.                                                                  |

### Authentication flow

| Option                                            | Default | Description                                                                                                |
|---------------------------------------------------|---------|--------------------------------------------------------------------------------------------------------------|
| `authentication-prompt-interval`                  | `10`    | Seconds between two authentication prompts for one player.                                                    |
| `skip-all-auth-checks`                            | `false` | Skip the authentication for every player, behind an authenticating [proxy](Proxies).                          |
| `skip-all-auth-checks-not-for-registered-players` | `true`  | With the skip active, a registered player must still log in.                                                  |
| `skip-all-auth-checks-not-for-operators`          | `true`  | With the skip active, an operator (op 2 or higher) must still log in.                                         |
| `disable-session-for-loopback`                    | `true`  | Never use a [session](Sessions) login when the connecting IP is a loopback address (`127.x` or `::1`). Prevents a takeover behind a reverse proxy that does not forward the real IP. |
| `disable-registration`                            | `false` | Block new registrations and kick an unregistered player at the join, for a pre-registered-only server.         |
| `require-registration-for-premium`                | `false` | With `enable-global-password`, a premium player registers once with the global password before the automatic login. See [Global password](Global-password). |

### EasyAuth Client companion (`client-mod`)

These options limit what a [companion client](EasyAuth-Client) may do on the packet channel.
EasyAuth announces the capabilities to the client on join, so a compliant client stops every
action that is disabled here.

| Option                           | Default   | Description                                                                                                          |
|----------------------------------|-----------|------------------------------------------------------------------------------------------------------------------------|
| `client-mod.allow-auto-login`    | `true`    | A companion client may log in with the stored password on a direct packet, without `/login` in the chat.                |
| `client-mod.allow-auto-register` | `true`    | A companion client may register automatically with a generated password.                                                |
| `client-mod.allow-session-token` | `true`    | Issue rotating "remember me" session tokens. EasyAuth stores only the SHA-256 hash. A token survives an IP change, and a password change revokes it. |
| `client-mod.session-token-ttl`   | `2592000` | How long an unused session token stays valid, in seconds. The default is 30 days.                                       |
| `client-mod.allow-passkey`       | `true`    | Allow the Ed25519 passkey login (challenge-response). Up to 5 keys for each account. `/account passkey` controls them.  |

### Logging and API

| Option                                                    | Default           | Description                                     |
|-----------------------------------------------------------|-------------------|---------------------------------------------------|
| `log-player-registration`                                 | `false`           | Log a registration at info level.                 |
| `log-player-login`                                        | `false`           | Log a login at info level.                        |
| `mojang-api-settings.url`                                 | Mojang lookup URL | The endpoint for the online-account verification. |
| `mojang-api-settings.connection-timeout` / `read-timeout` | `5000` / `5000`   | The Mojang API timeouts, in milliseconds.         |

### IP limits

The `ip-limit` block limits the accounts and the sessions for one IP. See [IP limits](IP-Limits)
for all the fields.

---

## `dialogs.conf`

See [Dialogs](Dialogs) for the full description.

| Option                                     | Default | Description                                                                             |
|--------------------------------------------|---------|-------------------------------------------------------------------------------------------|
| `enabled`                                  | `true`  | Master switch for the Dialog windows, on 1.21.6 and newer only.                            |
| `login` / `register` / `account` / `admin` | `true`  | Show the matching window.                                                                  |
| `can-close-with-escape`                    | `false` | Allow the ESC key to dismiss the login window and the registration window. Keep `false`.   |
| `allow-datapack-override`                  | `true`  | Let a datapack replace a window by id, `easyauth:login` for example.                       |

---

## `storage.conf`

See [Databases](Databases). Set `database-type` to `sqlite` (default), `mysql`, `mongodb` or
`postgresql`, then complete the matching block.

**SQLite backups**, for the SQLite backend only. EasyAuth writes a snapshot to a `backups` folder
next to the database file and never deletes a snapshot. `/auth backup` writes one on demand.

| Option            | Default | Description                                                |
|-------------------|---------|--------------------------------------------------------------|
| `backup-on-start` | `false` | Snapshot the database automatically when the server starts.  |
| `backup-on-stop`  | `false` | Snapshot the database automatically when the server stops.   |

---

## `translation.conf`

See [Translations](Translations). The file holds `enable-server-side-translation`,
`default-language`, and the per-message overrides.
