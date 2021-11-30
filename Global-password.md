# Locking server with global password

You can set global password for server. Setting it means users won't be able to register using their own password, nor will they be able to update it / unregister their account.

Player can log in with global password (so keep it in secret) or password set by `auth register`

Global password can be set in-game / using console with the following command;

`/auth setGlobalPassword <password>`

This will enable `globalPassword` config boolean, as well as write it (hashed) in config file.