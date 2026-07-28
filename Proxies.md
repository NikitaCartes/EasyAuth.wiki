# Running behind a proxy

EasyAuth has two ways to work behind a proxy, depending on what you need:

* **[AuthMe proxy-bridge](#authme-proxy-bridge-premium-auto-login-unofficial)** (below): let premium
  players auto-login passwordless while cracked players still register or log in, by speaking the
  AuthMeReloaded proxy protocol. Use this if you run a Velocity network with an AuthMe plugin.
* **[`skip-all-auth-checks`](#skipping-easyauths-checks-entirely)**: turn EasyAuth's
  enforcement off (wholly or partly) when the proxy already authenticates everyone.

---

# AuthMe proxy-bridge (premium auto-login, unofficial)

EasyAuth can speak the **[AuthMeReloaded](https://github.com/AuthMe/AuthMeReloaded)** proxy-bridge
protocol (channel `authme:main`). With it, an AuthMe Velocity plugin verifies premium (Mojang-paid)
players on the proxy and tells the EasyAuth backend "this player is verified, log them in without a
password", while cracked players keep registering or logging in with a password as usual. AuthMe
needs no changes. EasyAuth answers the same protocol.

**AuthMe links:**
[AuthMeReloaded (GitHub)](https://github.com/AuthMe/AuthMeReloaded) ·
[SpigotMC page](https://www.spigotmc.org/resources/authmereloaded.6269/) ·
[Velocity setup (wiki)](https://github.com/AuthMe/AuthMeReloaded/wiki/Velocity)

> Unofficial integration with a private, undocumented protocol of a specific AuthMe version. It can
> break on an AuthMe update (failures are safe: the player falls back to password login).
> Requires **Minecraft ≥ 1.19.4 (Fabric)** and **Velocity** (not BungeeCord). NeoForge is
> unsupported (no equivalent AuthMe proxy mod exists for it).

## How it works

1. The backend runs `online-mode=false`. A modern-forwarding mod (e.g.
   [FabricProxy-Lite](https://modrinth.com/mod/fabricproxy-lite)) receives the forwarded profile.
2. The AuthMe Velocity plugin force-verifies premium players (those on its premium list) against
   Mojang, then sends an HMAC-signed `perform.login` on `authme:main`.
3. EasyAuth verifies the HMAC and auto-logs the player in with no password prompt.
4. Offline players are never on the premium list, so they follow the normal password flow.

## Two different secrets

These are **not** the same value. Mixing them up is the most common setup mistake:

| Secret                | Between                             | Purpose                                            |
|-----------------------|------------------------------------|----------------------------------------------------|
| `forwarding.secret`   | Velocity and the forwarding mod     | authenticity of the forwarded profile (UUID or name) |
| `proxy-shared-secret` | AuthMe Velocity plugin and EasyAuth | authenticity of the `perform.login` message (HMAC) |

## EasyAuth config (`proxy.conf`)

```hocon
enabled=true
proxy-shared-secret="<same value as Hooks.proxySharedSecret in the AuthMe Velocity plugin>"
```

EasyAuth registers `/premium` only when `enabled=true`. Changing it takes effect after a server restart.

## Setup checklist

**Backend (this server):**
* `server.properties`: `online-mode=false`, `enforce-secure-profile=false`.
* Install the forwarding mod. Set its `secret` to Velocity's `forwarding.secret`.
* In `proxy.conf` set `enabled=true` and `proxy-shared-secret` (above).
* **Firewall the backend port** so only Velocity can reach it (mandatory for any offline backend
  behind a proxy: otherwise someone can connect directly and bypass auth).

**Velocity:**
* `player-info-forwarding-mode = "modern"`, plus the `forwarding.secret`.
* Install the [AuthMe Velocity plugin](https://github.com/AuthMe/AuthMeReloaded/wiki/Velocity). Set
  `proxySharedSecret` and list this backend under `authServers`. Either value of
  `premium.keepOfflineUuidCompatibility` works (see below).

## `keepOfflineUuidCompatibility`

EasyAuth keys its account data on the username, so both settings work for login. They differ only in
which UUID the backend sees for a premium player (and with it Minecraft's world data: inventory,
stats, advancements):

| Setting | Backend UUID for premium players | Notes |
|---------|----------------------------------|-------|
| `true` (default, simplest) | offline UUID `f(username)` | No data migration ever. Everyone shares the offline-UUID space. |
| `false` | real Mojang UUID | A premium player's existing offline-UUID world data migrates to their online UUID **automatically on join** (same as a normal online-mode server). For a one-off manual move use `/auth migrateUuid <offlineUuid> <onlineUuid>`. |

Pick `false` if you want premium players to carry their real Mojang UUID server-side (for skins or
other UUID-keyed plugins). Otherwise `true` is the no-migration default.

## Enrolling a premium player: `/premium`

On a fresh offline server nobody is premium yet, so a premium player opts in once:

| Command                       | Effect                                                                     |
|-------------------------------|----------------------------------------------------------------------------|
| `/premium enable <password>`  | Start premium verification (after a password check and Mojang name lookup).|
| `/premium disable <password>` | Go back to password login.                                                 |

After `/premium enable`, **reconnect**. The proxy now force-verifies you against Mojang. On success
it confirms you as premium, and you join without a password from then on. EasyAuth sends players
already marked online (`/account online`) to the proxy automatically. They need no extra step.

> A cracked player who runs `/premium enable` for a name they don't own will fail Mojang
> verification on the proxy on reconnect (they cannot prove ownership). They should `/premium
> disable` to return to password login.

## Security notes

* Trust comes only from the HMAC-signed `perform.login` (30-second replay window). A wrong or
  missing `proxy-shared-secret` silently disables passwordless login: players fall back to
  passwords. Enable EasyAuth `debug` to see rejection reasons.
* `online-mode=false` means the backend never talks to Mojang itself. The backend UUID stays the
  offline UUID, and premium proof arrives out-of-band in `perform.login`.

---

# Skipping EasyAuth's checks entirely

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
  online UUID. Otherwise [AutoLogin](AutoLogin-Mojang-accounts) and UUID-based features won't work
  correctly.
* The two `…-not-for-…` exceptions let you keep a normal login flow for registered users and
  admins while skipping it for everyone else.
