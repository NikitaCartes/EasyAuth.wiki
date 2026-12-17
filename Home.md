### Welcome to the EasyAuth wiki!

You can find explanation for [configuration file here](https://github.com/NikitaCartes/EasyAuth/wiki/Config).

Offline and premium players with one nickname: [Premium nickname migration](https://github.com/NikitaCartes/EasyAuth/wiki/Premium-nickname-migration).
 
### Luckperms Integration
- LuckPerms context:
    - `easyauth:authenticated`: true if player is authenticated
    - `easyauth:online_account`: true if player is using Mojang account
- [Permission](https://github.com/NikitaCartes/EasyAuth/wiki/Permissions)

### Player commands:

* `/login <password>`, `/l <password>` - logins the user
* `/logout` - de-authenticate the user and end the [session](https://github.com/NikitaCartes/EasyAuth/wiki/Sessions). Not available for players that skip the authentication, for example premium players with `premium-auto-login`
* `/register <password> <password>`, `/reg <password> <password>` - registers the user
  * With a single-use [global password](https://github.com/NikitaCartes/EasyAuth/wiki/Global-password): `/register <global password> <password> <password>`
  * With a global password that is not single-use, `/register` is not available
* `/account` - managing your account
  * `unregister <password>` - deletes your account
  * `changePassword <old password> <new password>` - changes your password  
    **Note**: As a password you can use `singleWord`, `words_with_underscores`, `"quoted phrase"` or `"phrase with &$@#"`
  * `online <password> [confirm]` - mark your account as online. Without `true` as `confirm`, the command shows a warning
* `/claim` - takes the nickname from an offline account and starts with a new player, see [Premium nickname migration](https://github.com/NikitaCartes/EasyAuth/wiki/Premium-nickname-migration)
* `/migrate <new nickname> <password>` - moves an offline account that lost its nickname to a new nickname, see [Premium nickname migration](https://github.com/NikitaCartes/EasyAuth/wiki/Premium-nickname-migration)

### Admin commands (require op privileges):

* `/auth` - admin command
    * `reload` - reloads config
    * `setGlobalPassword <password> [singleUse]` - sets the [global password](https://github.com/NikitaCartes/EasyAuth/wiki/Global-password) for the server. `singleUse` sets `single-use-global-password`, default `false`
    * `setSpawn` `[<dimension id> <x> <y> <z> [<yaw> <pitch>]]` - sets the [spawn](https://github.com/NikitaCartes/EasyAuth/wiki/Coordinate-Hiding), where players teleported temporarily during a login process. The command also sets `hide-player-coords` to `true`
    * `remove <username>` - removes user's account from a database. When the player is on the server, the server kicks the player
    * `update <username> <password>` - updates user's password
    * `register <username> <password>` - creates the user account
    * `list` - print all registered players
    * `getPlayerInfo <username>` - print player info
    * `getOnlinePlayers` - get info about online players
    * `markAsOffline <username>` - mark player as offline player
    * `markAsOnline <username>` - mark player as online player
    * `setUuid <username> <uuid>` - sets a forced UUID. The player gets this UUID in place of the offline or the premium UUID. When the player is on the server, the server kicks the player
    * `clearUuid <username>` - removes the forced UUID. When the player is on the server, the server kicks the player
    * `getUuid <username>` - prints the offline UUID, the forced UUID and the UUID of the player on the server
