## Config files

EasyAuth stores its configuration in `config/EasyAuth/` as [HOCON](https://github.com/lightbend/config/blob/main/HOCON.md)
(`.conf`) files. Every option carries an inline comment describing it. Old configs are backed up
to `config/EasyAuth/backup/` whenever a file is rewritten.

| File               | Contents                                                                                       |
|--------------------|------------------------------------------------------------------------------------------------|
| `main.conf`        | Most common settings                                                                           |
| `extended.conf`    | Less common / advanced settings                                                                |
| `storage.conf`     | [Database](Databases) selection and credentials                                                |
| `dialogs.conf`     | [Dialog window](Dialogs) settings (1.21.6+)                                                    |
| `translation.conf` | [Translation](Translations) overrides                                                          |
| `technical.conf`   | Managed by the mod — **do not edit** (holds the hashed global password and detected-mod flags) |

> **Key names use `kebab-case`** and match the names below exactly (e.g. `hide-player-coords`).

### Reloading

Configs can be reloaded while the server is running:

* `/auth reload` — reloads EasyAuth only
* `/reload` — reloads data packs **and** EasyAuth

A few options (noted below) only take effect after a full server restart.

---

## `main.conf`

| Option                         | Default            | Description                                                                                                                                   |
|--------------------------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `premium-auto-login`           | `true`             | Online (premium) players skip authentication. Requires `online-mode=true` in `server.properties`. See [AutoLogin](AutoLogin-Mojang-accounts). |
| `offline-by-default`           | `false`            | Treat every player as offline until they run `/account online`. Avoids "invalid session" errors.                                              |
| `floodgate-auto-login`         | `true`             | Bedrock ([Floodgate](Integrations)) players skip authentication.                                                                              |
| `session-timeout`              | `86400`            | [Session](Sessions) length in seconds (auto-login from the same IP). `-1` disables sessions.                                                  |
| `max-login-tries`              | `3`                | Wrong-password attempts before kicking. `-1` = unlimited (not recommended).                                                                   |
| `kick-timeout`                 | `60`               | Seconds before an unauthenticated player is kicked.                                                                                           |
| `reset-login-attempts-timeout` | `120`              | Seconds a player must wait after being kicked for too many attempts.                                                                          |
| `enable-global-password`       | `false`            | Force a [global password](Global-password). Usually set via `/auth setGlobalPassword`.                                                        |
| `single-use-global-password`   | `false`            | Global password is only for registration vs. for every login. See [Global password](Global-password). Restart required.                       |
| `hide-player-coords`           | `false`            | Teleport joining players to a fixed spawn to hide their real coordinates. See [Coordinate hiding](Coordinate-Hiding).                         |
| `vanish-until-auth`            | `true`             | Hide unauthenticated players from others (requires the [Vanish](Integrations) mod, Fabric only).                                              |
| `enable-otp`                   | `true`             | Allow players to protect their account with [two-factor authentication](Two-Factor-Auth) (TOTP).                                              |
| `world-spawn`                  | overworld `0 64 0` | The location players are teleported to when `hide-player-coords` is on. Set with `/auth setSpawn`.                                            |
| `debug`                        | `false`            | Write extra information to `debug.log`.                                                                                                       |
| `config-version`               | _(managed)_        | Used for automatic config migration. Do not change.                                                                                           |

---

## `extended.conf`

### What unauthenticated players may do
All default to `false` (blocked) unless noted:

| Option                     | Default  | Allows while not logged in…                               |
|----------------------------|----------|-----------------------------------------------------------|
| `allow-chat`               | `false`  | sending chat messages                                     |
| `allow-movement`           | `false`  | moving                                                    |
| `allow-block-interaction`  | `false`  | right-clicking blocks (chests, doors…)                    |
| `allow-block-breaking`     | `false`  | breaking/punching blocks                                  |
| `allow-entity-interaction` | `false`  | right-clicking entities (villagers…)                      |
| `allow-entity-attacking`   | `false`  | attacking entities                                        |
| `allow-item-dropping`      | `false`  | dropping items                                            |
| `allow-item-moving`        | `false`  | moving items in the inventory                             |
| `allow-item-using`         | `false`  | using items (bow, food…)                                  |
| `hide-inventory`           | `true`   | (inverse) hides the player's inventory contents from them |

### Commands & packets while not logged in

| Option                            | Default  | Description                                                                                                           |
|-----------------------------------|----------|-----------------------------------------------------------------------------------------------------------------------|
| `allow-commands`                  | `false`  | Allow **all** commands. (`/login`, `/register` etc. always work.)                                                     |
| `allowed-commands`                | `[]`     | Whitelist of commands allowed for unauthenticated players (prefix match).                                             |
| `allow-custom-packets-for-non-op` | `false`  | Process custom payload / click-action packets from non-op players.                                                    |
| `allow-custom-packets`            | `false`  | Process custom packets from **all** players (overrides the option above).                                             |
| `allowed-custom-packets`          | `[]`     | Whitelist of custom packet identifiers (e.g. `voicechat:request_secret`). Enable `debug` to see declined identifiers. |
| `allow-all-packets`               | `false`  | Process **all** packets (overrides the two options above).                                                            |

### Player state & protection

| Option                          | Default  | Description                                                                                                |
|---------------------------------|----------|------------------------------------------------------------------------------------------------------------|
| `player-invulnerable`           | `true`   | Player takes no damage before authentication.                                                              |
| `player-ignored`                | `true`   | Mobs ignore the player before authentication.                                                              |
| `teleportation-timeout-ms`      | `20`     | Min. ms between teleport-back packets for an unauthenticated player (per player). `0` disables throttling. |
| `try-portal-rescue`             | `true`   | Rescue players stuck inside a portal on login. See [Portal rescue](Portal-Rescue).                         |
| `prevent-another-location-kick` | `true`   | Stop the "logged in from another location" kick when a duplicate name joins.                               |

### Passwords & usernames

| Option                               | Default                | Description                                                             |
|--------------------------------------|------------------------|-------------------------------------------------------------------------|
| `min-password-length`                | `4`                    | Minimum password length.                                                |
| `max-password-length`                | `-1`                   | Maximum password length. `-1` = no limit.                               |
| `username-regexp`                    | `^[a-zA-Z0-9_]{3,16}$` | Valid-username regex. See [Username restriction](Username-Restriction). |
| `floodgate-bypass-regex`             | `true`                 | Let Floodgate (Bedrock) players bypass the username regex.              |
| `allow-case-insensitive-username`    | `false`                | Allow joining with a previously registered name in a different case.    |
| `aliases.login` / `aliases.register` | `true` / `true`        | Enable the `/l` and `/reg` aliases.                                     |

### Online accounts & UUIDs

| Option                                          | Default  | Description                                                                                                                                   |
|-------------------------------------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `forced-offline-uuid`                           | `false`  | Rewrite player UUIDs to offline style. Only for migrating an old offline server — read the warning on [AutoLogin](AutoLogin-Mojang-accounts). |
| `prevent-offline-players-with-online-usernames` | `false`  | Block offline players who use a name that belongs to a real Mojang account.                                                                   |
| `check-offline-players-with-online-usernames`   | `false`  | Re-check offline players against the Mojang API on every join.                                                                                |

### Authentication flow

| Option                                            | Default  | Description                                                                           |
|---------------------------------------------------|----------|---------------------------------------------------------------------------------------|
| `authentication-prompt-interval`                  | `10`     | Seconds between re-prompting a player to authenticate.                                |
| `skip-all-auth-checks`                            | `false`  | Skip authentication for everyone — for use behind an authenticating [proxy](Proxies). |
| `skip-all-auth-checks-not-for-registered-players` | `true`   | When skipping, still require registered players to log in.                            |
| `skip-all-auth-checks-not-for-operators`          | `true`   | When skipping, still require operators (op ≥ 2) to log in.                            |

### Logging & API

| Option                                                    | Default           | Description                              |
|-----------------------------------------------------------|-------------------|------------------------------------------|
| `log-player-registration`                                 | `false`           | Log registrations at info level.         |
| `log-player-login`                                        | `false`           | Log logins at info level.                |
| `mojang-api-settings.url`                                 | Mojang lookup URL | Endpoint used to verify online accounts. |
| `mojang-api-settings.connection-timeout` / `read-timeout` | `5000` / `5000`   | Mojang API timeouts (ms).                |

### IP limits
The `ip-limit` block restricts accounts/sessions per IP — see [IP limits](IP-Limits) for all fields.

---

## `dialogs.conf`
See [Dialogs](Dialogs) for the full description.

| Option                                     | Default  | Description                                                         |
|--------------------------------------------|----------|---------------------------------------------------------------------|
| `enabled`                                  | `true`   | Master switch for Dialog windows (1.21.6+ only).                    |
| `login` / `register` / `account` / `admin` | `true`   | Show the respective window.                                         |
| `can-close-with-escape`                    | `false`  | Allow dismissing the login/register window with ESC (keep `false`). |
| `allow-datapack-override`                  | `true`   | Let a datapack replace a window by id (e.g. `easyauth:login`).      |

---

## `storage.conf`
See [Databases](Databases). Set `database-type` to `sqlite` (default), `mysql`, `mongodb` or `postgresql`,
then fill in the matching block.

---

## `translation.conf`
See [Translations](Translations). Holds `enable-server-side-translation`, `default-language`, and
per-message overrides.
