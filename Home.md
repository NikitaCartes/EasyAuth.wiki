### Welcome to the EasyAuth wiki!

You can find an explanation of the [configuration file here](https://github.com/NikitaCartes/EasyAuth/wiki/Config).

### Commands

Also check the [permissions](https://github.com/NikitaCartes/EasyAuth/wiki/Permissions) for them

### Player commands:

* `/login <password>`, `/l <password>` - logs in the user
* `/logout` - de-authenticates the user
* `/register <password> <password>` - registers the user
* `/account` - manages your account
  * `unregister <password>` - deletes your account
  * `changePassword <old password> <new password>` - changes your password  
    **Note**: As a password you can use `singleWord`, `words_with_underscores`, `"quoted phrase"` or `"phrase with &$@#"`

### Admin commands (require op privileges):

* `/auth` - admin command
  * `reload` - reloads the config
  * `setGlobalPassword <password>` - sets the [global password](https://github.com/NikitaCartes/EasyAuth/wiki/Global-password) for the server
  * `setSpawn` `[<dimension id> <x> <y> <z>]` - sets the [spawn](https://github.com/NikitaCartes/EasyAuth/wiki/Coordinate-Hiding), where players are teleported temporarily during the login process
  * `remove <uuid>` - removes the user's account from the database
  * `update <uuid> <password>` - updates the user's password
  * `register <uuid> <password>` - creates the user account
  * `uuid <player>` - gives the correct offline UUID for the player nickname in lower case
  * `addToForcedOffline <player>` - adds the player to the [`forcedOfflinePlayers`](https://github.com/NikitaCartes/EasyAuth/wiki/AutoLogin-Mojang-accounts) list
  * `list` - prints all registered players
    * Note: right now, it shows only the players who have logged in since the last start
