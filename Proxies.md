# Running behind a proxy

EasyAuth has two ways to work behind a proxy:

* **[AuthMe proxy-bridge](#authme-proxy-bridge-premium-auto-login-unofficial)**: A premium player
  logs in without a password, and a cracked player still registers or logs in. Use the bridge on a
  Velocity network with an AuthMe plugin
* **[`skip-all-auth-checks`](#skipping-the-easyauth-checks)**: EasyAuth stops its own enforcement,
  in whole or in part, because the proxy already authenticates every player

---

## AuthMe proxy-bridge (premium auto-login, unofficial)

EasyAuth implements the proxy-bridge protocol of
**[AuthMeReloaded](https://github.com/AuthMe/AuthMeReloaded)** on the channel `authme:main`. An
AuthMe Velocity plugin verifies a premium (Mojang-paid) player on the proxy, then tells the
EasyAuth backend to log that player in without a password. A cracked player keeps the normal
password flow. AuthMe needs no change, because EasyAuth answers the same protocol.

**AuthMe links:**
[AuthMeReloaded (GitHub)](https://github.com/AuthMe/AuthMeReloaded) ·
[SpigotMC page](https://www.spigotmc.org/resources/authmereloaded.6269/) ·
[Velocity setup (wiki)](https://github.com/AuthMe/AuthMeReloaded/wiki/Velocity)

> The integration is unofficial and uses a private, undocumented protocol of one AuthMe version.
> An AuthMe update can break the integration. A failure is safe, because the player falls back to
> the password login. The bridge needs **Minecraft 1.19.4 or newer (Fabric)** and **Velocity**.
> BungeeCord and NeoForge have no equivalent AuthMe proxy mod, so the bridge does not work there.

### How the bridge works

1. The backend runs `online-mode=false`. A modern-forwarding mod, such as
   [FabricProxy-Lite](https://modrinth.com/mod/fabricproxy-lite), receives the forwarded profile.
2. The AuthMe Velocity plugin verifies a premium player against Mojang, then sends an HMAC-signed
   `perform.login` on `authme:main`.
3. EasyAuth verifies the HMAC and authenticates the player without a password prompt.
4. An offline player is never on the premium list and follows the normal password flow.

### Two different secrets

The two secrets below hold different values. A confusion between the two is the most common setup
mistake:

| Secret                | Between                             | Purpose                                              |
|-----------------------|-------------------------------------|--------------------------------------------------------|
| `forwarding.secret`   | Velocity and the forwarding mod     | Authenticity of the forwarded profile (UUID or name)   |
| `proxy-shared-secret` | AuthMe Velocity plugin and EasyAuth | Authenticity of the `perform.login` message (HMAC)     |

### EasyAuth config (`proxy.conf`)

```hocon
enabled=true
proxy-shared-secret="<same value as Hooks.proxySharedSecret in the AuthMe Velocity plugin>"
```

EasyAuth registers `/premium` only with `enabled=true`. A change of `enabled` takes effect after a
server restart.

### Setup checklist

**Warning: firewall the backend port, so that only Velocity can reach the backend.** The firewall
is mandatory for any offline backend behind a proxy. Without the firewall, a player connects
directly to the backend and bypasses the authentication.

Backend (this server):

* `server.properties`: `online-mode=false` and `enforce-secure-profile=false`
* Install the forwarding mod. Set its `secret` to the `forwarding.secret` of Velocity
* In `proxy.conf`, set `enabled=true` and `proxy-shared-secret`

Velocity:

* Set `player-info-forwarding-mode = "modern"`, and set the `forwarding.secret`
* Install the [AuthMe Velocity plugin](https://github.com/AuthMe/AuthMeReloaded/wiki/Velocity).
  Set `proxySharedSecret` and list this backend under `authServers`. Both values of
  `premium.keepOfflineUuidCompatibility` work. See below

### `keepOfflineUuidCompatibility`

EasyAuth keys the account data on the username, so both values work for the login. The values
differ only in the UUID that the backend sees for a premium player. The UUID decides which world
data the player gets: inventory, stats and advancements.

| Setting | Backend UUID for a premium player | Notes |
|---------|-----------------------------------|-------|
| `true` (default, simplest) | Offline UUID `f(username)` | No data migration ever happens. Every player shares the offline-UUID space. |
| `false` | Real Mojang UUID | EasyAuth migrates the existing offline-UUID world data of a premium player to the online UUID **on join**, the same as a normal online-mode server. For a single manual move, run `/auth migrateUuid <offlineUuid> <onlineUuid>`. |

Set `false` when a premium player must carry the real Mojang UUID on the backend, for skins or for
another UUID-keyed plugin. Otherwise keep the default `true`, which needs no migration.

### Enrolling a premium player: `/premium`

On a fresh offline server, no player is premium yet, so a premium player enrolls once:

| Command                       | Effect                                                                      |
|-------------------------------|-------------------------------------------------------------------------------|
| `/premium enable <password>`  | Start the premium verification, after a password check and a Mojang name lookup. |
| `/premium disable <password>` | Return to the password login.                                                  |

After `/premium enable`, the player reconnects. The proxy then verifies the player against Mojang.
On success, the proxy confirms the player as premium, and every later join needs no password.
EasyAuth sends a player who is already marked online (`/account online`) to the proxy
automatically, so that player needs no extra step.

> A cracked player who runs `/premium enable` for a name of another owner fails the Mojang
> verification on the proxy at the next reconnect, because the player cannot prove the ownership.
> `/premium disable` returns that player to the password login.

### Security notes

* The HMAC-signed `perform.login` is the only source of trust, and the replay window is 30
  seconds. A wrong or missing `proxy-shared-secret` disables the passwordless login silently, and
  players fall back to passwords. Set EasyAuth `debug` to `true` to see the rejection reasons.
* With `online-mode=false`, the backend never contacts Mojang. The backend UUID stays the offline
  UUID, and the premium proof arrives separately in `perform.login`.

---

## Skipping the EasyAuth checks

Behind a proxy that already authenticates every player, a second login prompt from EasyAuth is
normally unwanted. The `skip-all-auth-checks` option in `extended.conf` disables the EasyAuth
enforcement:

```hocon
skip-all-auth-checks=false
skip-all-auth-checks-not-for-registered-players=true
skip-all-auth-checks-not-for-operators=true
```

| Option                                            | Default | Description                                                                     |
|---------------------------------------------------|---------|-----------------------------------------------------------------------------------|
| `skip-all-auth-checks`                            | `false` | Skip the authentication for every player, for a proxy-authenticated setup.        |
| `skip-all-auth-checks-not-for-registered-players` | `true`  | A registered player must still log in, even with the skip active.                 |
| `skip-all-auth-checks-not-for-operators`          | `true`  | An operator (op 2 or higher) must still log in, even with the skip active.        |

### Notes

* With `skip-all-auth-checks=true`, a player who skips the login cannot run `unregister` or
  `logout`, because there is no session to leave.
* Configure the proxy with correct player-info forwarding, so that the backend sees the real
  online UUID. Without correct forwarding,
  [AutoLogin](AutoLogin-Mojang-accounts) and the UUID-based features work incorrectly.
* The two `…-not-for-…` options keep the normal login flow for registered players and for admins,
  and skip the login for every other player.
