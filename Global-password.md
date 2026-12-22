# Locking a server with a global password

You can set a global password for the server. There are two settings in `main.conf` for this:
1) `enable-global-password`
2) `single-use-global-password`

| enable-global-password | single-use-global-password | Description                                                                                                      |
|------------------------|----------------------------|------------------------------------------------------------------------------------------------------------------|
| true                   | true                       | The global password works only for registration. After that, the player logs in with their own password.        |
| true                   | false                      | Registration is disabled. Players log in with the global password (or a password set by an admin).              |
| false                  | true / false               | Normal registration and login. The global password is not used.                                                  |

With a single-use global password, players register with `/register <global password> <password> <password>`.

With a global password that is not single-use:
- `/register` is not available
- `/account unregister` and `/account changePassword` refuse the request
- A player with a password from `/auth register` or `/auth update` can also log in with that password.

To set the global password in game or from the console, use this command:

`/auth setGlobalPassword <password> [singleUse]`

The command enables the `enable-global-password` option and writes the hashed password to `technical.conf`.
The command also sets `single-use-global-password` to the value of `singleUse`. Without `singleUse`, the value is `false`.

Before 26.4, `/auth setGlobalPassword` and `/auth reload` create the `/register` command again with the new values.
On 26.4 and later, a change of `enable-global-password` or `single-use-global-password` needs a server restart.
