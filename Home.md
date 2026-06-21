### Welcome to the EasyAuth wiki!

EasyAuth is a server-side authentication mod for **Fabric** and **NeoForge**. It blocks
unauthenticated players from acting (moving, breaking/placing blocks, using the inventory,
running commands, chatting…) until they log in or register.

Supported game versions: Fabric **1.19.4 – 26.2**, NeoForge **1.21 – 26.2**.
Some features depend on the version/loader and are noted on their pages.

* Start with the [configuration reference](Config).
* See [Permissions](Permissions) for command permission nodes.
* On Minecraft **1.21.6+** players use clickable [Dialog windows](Dialogs) instead of typing commands.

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

### Luckperms Integration
- LuckPerms context:
    - `easyauth:authenticated`: true if player is authenticated
    - `easyauth:online_account`: true if player is using Mojang account
- [Permission](https://github.com/NikitaCartes/EasyAuth/wiki/Permissions)

### More

* [Databases](Databases) — SQLite (default), MySQL, MongoDB, PostgreSQL
* [Integrations](Integrations) — Floodgate, Vanish, LuckPerms, Permissions API
* [Proxies](Proxies) — running behind Velocity / BungeeCord
* [Translations](Translations) — server-side translation and how to contribute
