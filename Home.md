### Welcome to the EasyAuth wiki!

EasyAuth is an authentication mod for **Fabric** and **NeoForge**. It blocks
unauthenticated players from acting (moving, breaking/placing blocks, using the inventory,
running commands, chatting…) until they log in or register.

The jar is **universal**: on a server it is the authentication mod, installed on a client it
becomes [EasyAuth Client](EasyAuth-Client) — an auto-login companion.

Supported game versions: Fabric **1.19.4 – 26.2**, NeoForge **1.21 – 26.1**.
Some features depend on the version/loader and are noted on their pages.

* Start with the [configuration reference](Config).
* See [Permissions](Permissions) for command permission nodes.
* On Minecraft **1.21.6+** players use clickable [Dialog windows](Dialogs) instead of typing commands.
* Players with the [client companion](EasyAuth-Client) log in automatically and don't see the prompts at all.

### Player commands

* `/login <password>`, `/l <password>` — log in
* `/register <password> <password>`, `/reg <password> <password>` — register a new account
* `/logout` — de-authenticate yourself
* `/account` — opens the account menu ([Dialog](Dialogs) on 1.21.6+), otherwise prints the actions below
  * `unregister <password>` — delete your account
  * `changePassword <old> <new>` — change your password
  * `online <password> [confirm]` — mark your account as a Mojang ([online](AutoLogin-Mojang-accounts)) account
  * `session [<seconds>]` — show or set your personal [session](Sessions) length (`0` = server default, `-1` = always require login)
  * `dialog <true|false>` — show the login window or fall back to the chat prompt on join
  * `otp enable [<code>]` / `otp disable <code>` / `otp` — set up, turn off or check [two-factor auth](Two-Factor-Auth)
  * `passkey [revoke]` — count or revoke the [companion-mod](EasyAuth-Client) passkeys on your account
* `/premium enable|disable <password>` — opt into passwordless premium auto-login (only with the [AuthMe proxy-bridge](Proxies))

> **Note on passwords:** a password can be a `singleWord`, `words_with_underscores`,
> a `"quoted phrase"`, or `"a phrase with &$@#"`. Special characters are supported.

### Admin commands (require op / permission)

`/auth` opens the [admin panel](Dialogs) on 1.21.6+; every action also has a subcommand:

* `reload` — reload the config files
* `setGlobalPassword <password> [singleUse]` — set the [global password](Global-password)
* `setSpawn [<dimension> <x> <y> <z> <yaw> <pitch>]` — set the temporary login [spawn](Coordinate-Hiding) (no args = your current position)
* `register <username> <password>` — create an account
* `update <username> <password>` — change a player's password
* `remove <username>` — delete an account
* `list` — list registered players
* `getPlayerInfo <username>` — print stored data for a player
* `getOnlinePlayers` — print auth/online state of currently connected players
* `markAsOnline <username>` / `markAsOffline <username>` — set a player's [online-account](AutoLogin-Mojang-accounts) flag
* `getUuid <username>` — show offline / forced / current UUID
* `setUuid <username> <uuid>` / `clearUuid <username>` — manage a player's [forced UUID](UUID-Management)
* `accounts <username>` — list every registered account sharing the player's last-login IP
* `resetOtp <username>` — clear a player's [two-factor auth](Two-Factor-Auth) (lost authenticator device)
* `forceLogin <username>` — authenticate an online, registered player without their password (external verification, e.g. a Discord bot)
* `migrate <oldName> <newName>` — move an account and its world data (playerdata, stats, advancements) to a new username
* `migrateUuid <fromUuid> <toUuid>` — move a player's world data between two UUIDs
* `backup` — write a timestamped [database](Databases) snapshot (SQLite only)

### Luckperms Integration
- LuckPerms context:
    - `easyauth:authenticated`: true if player is authenticated
    - `easyauth:online_account`: true if player is using Mojang account
- [Permission](https://github.com/NikitaCartes/EasyAuth/wiki/Permissions)

### More

* [EasyAuth Client](EasyAuth-Client) — the client companion: auto-login, passkeys, "remember me" tokens
* [Databases](Databases) — SQLite (default), MySQL, MongoDB, PostgreSQL
* [Integrations](Integrations) — Floodgate, Vanish, LuckPerms, Permissions API
* [Proxies](Proxies) — running behind Velocity / BungeeCord
* [Translations](Translations) — server-side translation and how to contribute
