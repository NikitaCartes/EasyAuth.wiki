### Welcome to the EasyAuth wiki!

You can find explanation for [configuration file here](https://github.com/NikitaCartes/EasyAuth/wiki/Config).

### Commmands

Also check [permission](https://github.com/NikitaCartes/EasyAuth/wiki/Permissions) for them

### Player commands:

* `/login <password>`, `/l <password>` - logins the user
* `/logout` - de-authenticate the user
* `/register <password> <password>` - registers the user
* `/account` - managing your account
  * `unregister <password>` - deletes your account
  * `changePassword <old password> <new password>` - changes your password  
    **Note**: As a password you can use `singleWord`, `words_with_underscores`, `"quoted phrase"` or `"phrase with &$@#"`

### Admin commands (require op privileges):

* `/auth` - admin command
  * `reload` - reloads config
  * `setGlobalPassword <password>` - sets the [global password](https://github.com/NikitaCartes/EasyAuth/wiki/Global-password) for the server
  * `setSpawn` `[<dimension id> <x> <y> <z>]` - sets the [spawn](https://github.com/NikitaCartes/EasyAuth/wiki/Coordinate-Hiding), where players teleported temporarily during login process
  * `remove <uuid>` - removes user's account from database
  * `update <uuid> <password>` - updates user's password
  * `register <uuid> <password>` - creates the user account
  * `uuid <player>` - give correct offline uuid fot that player nickname in lower case
  * `auth addToForcedOffline <player>` - add player in [`forcedOfflinePlayers`](https://github.com/NikitaCartes/EasyAuth/wiki/AutoLogin-Mojang-accounts) list
  * `list` - print all registered players
    * Note: right now show only that players who are a login since last start
