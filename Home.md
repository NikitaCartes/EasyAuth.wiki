Welcome to the SimpleAuth wiki!

Player commands:

* `/login <password>` - logins the user
* `/register <password> <password>` - registers the user
* `/account` - managing your account
    * `unregister <password>` - deletes your account
    * `changePassword <old password> <new password>` - changes your password

Admin commands (require op privilegies):

* `/auth` - admin command
    * `reload` - reloads config
    * `setGlobalPassword <password>` - sets the [global password](https://github.com/samolego/SimpleAuth/wiki/Locking-server-with-global-password) for the server
    * `setSpawn` `[<dimension id> <x> <y> <z>]` - sets the [spawn](https://github.com/samolego/SimpleAuth/wiki/Coordinate-Hiding), where players are teleported temporarily during login proccess
    * `remove <uuid>` - removes user's account from database
    * `update <uuid> <password>` - updates user's password
    * `register <uuid> <password>` - creates the user account