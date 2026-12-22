# Locking a server with a global password

You can set a global password for the server. Then users cannot register with their own password, update it, or unregister their account.

A player can log in with the global password (so keep it secret) or with a password set by `/auth register`.

To set the global password in game or from the console, use this command:

`/auth setGlobalPassword <password>`

The command sets `enableGlobalPassword` to `true` and writes the hashed password to `globalPassword` in the config file.