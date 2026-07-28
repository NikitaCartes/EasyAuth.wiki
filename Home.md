### Welcome to the EasyAuth wiki!

EasyAuth is an authentication mod for **Fabric** and **NeoForge**. EasyAuth blocks an
unauthenticated player from movement, from block breaking and block placement, from inventory use,
from commands and from chat. The block stays until the player logs in or registers.

The jar is **universal**. On a server, the jar is the authentication mod. On a client, the same
jar is [EasyAuth Client](EasyAuth-Client), an auto-login companion.

Supported game versions: Fabric **1.19.4 to 26.2**, NeoForge **1.21 to 26.1**. Some features
depend on the game version and on the loader. The page of each feature names the requirements.

* Start with the [configuration reference](Config)
* See [Permissions](Permissions) for the command permission nodes
* On Minecraft **1.21.6 and newer**, players use clickable [Dialog windows](Dialogs) instead of typed commands
* A player with the [client companion](EasyAuth-Client) logs in automatically and never sees a prompt

### Player commands

* `/login <password>`, `/l <password>`: Log in
* `/register <password> <password>`, `/reg <password> <password>`: Register a new account
* `/logout`: Log out
* `/account`: Open the account menu ([Dialog](Dialogs) on 1.21.6 and newer). On an older version, print the actions below
  * `unregister <password>`: Delete the account
  * `changePassword <old> <new>`: Change the password
  * `online <password> [confirm]`: Mark the account as a Mojang ([online](AutoLogin-Mojang-accounts)) account
  * `session [<seconds>]`: Show or set the personal [session](Sessions) length (`0` = server default, `-1` = always require login)
  * `dialog <true|false>`: Show the login window, or fall back to the chat prompt on join
  * `otp enable [<code>]` / `otp disable <code>` / `otp`: Set up, disable or check [two-factor authentication](Two-Factor-Auth)
  * `passkey [revoke]`: Count or revoke the [companion-mod](EasyAuth-Client) passkeys on the account
* `/premium enable|disable <password>`: Enable passwordless premium auto-login (only with the [AuthMe proxy-bridge](Proxies))

> **Note on passwords:** a password can be a `singleWord`, `words_with_underscores`,
> a `"quoted phrase"`, or `"a phrase with &$@#"`. Special characters work.

### Admin commands (require op or a permission)

`/auth` opens the [admin panel](Dialogs) on 1.21.6 and newer. Every action also has a subcommand:

* `reload`: Reload the config files
* `setGlobalPassword <password> [singleUse]`: Set the [global password](Global-password)
* `setSpawn [<dimension> <x> <y> <z> <yaw> <pitch>]`: Set the temporary login [spawn](Coordinate-Hiding). Without an argument, the command uses the current position of the sender
* `register <username> <password>`: Create an account
* `update <username> <password>`: Change the password of a player
* `remove <username>`: Delete an account
* `list`: List the registered players
* `getPlayerInfo <username>`: Print the stored data of a player
* `getOnlinePlayers`: Print the authentication state and the online state of the connected players
* `markAsOnline <username>` / `markAsOffline <username>`: Set the [online-account](AutoLogin-Mojang-accounts) flag of a player
* `getUuid <username>`: Show the offline UUID, the forced UUID and the current UUID
* `setUuid <username> <uuid>` / `clearUuid <username>`: Control the [forced UUID](UUID-Management) of a player
* `accounts <username>`: List every registered account that shares the last-login IP of the player
* `resetOtp <username>`: Clear the [two-factor authentication](Two-Factor-Auth) of a player who lost the authenticator device
* `forceLogin <username>`: Authenticate an online, registered player without a password, after external verification by a Discord bot for example
* `migrate <oldName> <newName>`: Move an account and its world data (playerdata, stats, advancements) to a new username
* `migrateUuid <fromUuid> <toUuid>`: Move the world data of a player between two UUIDs
* `backup`: Write a timestamped [database](Databases) snapshot (SQLite only)

### LuckPerms integration

With LuckPerms installed, EasyAuth registers two contexts:

* `easyauth:authenticated`: `true` when the player is authenticated
* `easyauth:online_account`: `true` when the player uses a Mojang account

See [Permissions](Permissions) for the command permission nodes.

### More

* [EasyAuth Client](EasyAuth-Client): the client companion (auto-login, passkeys, "remember me" tokens)
* [Databases](Databases): SQLite (default), MySQL, MongoDB, PostgreSQL
* [Integrations](Integrations): Floodgate, Vanish, LuckPerms, Permissions API
* [Proxies](Proxies): Velocity and BungeeCord
* [Translations](Translations): server-side translation, and how to contribute
