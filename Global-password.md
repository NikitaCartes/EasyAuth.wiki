# Locking server with global password

You can set a global password for server. There are two settings in `main.conf` for this:
1) `enable-global-password`
2) `single-use-global-password`

| enable-global-password | single-use-global-password | Description                                                                                                      |
|------------------------|----------------------------|------------------------------------------------------------------------------------------------------------------|
| true                   | true                       | Global password can be used only for registration, after that, the player should log in with their own password. |
| true                   | false                      | Registration is disabled, players should log in with global password (or password set by admin).                 |
| false                  | true / false               | Normal registration/login process, global password is not used.                                                  |

Global password can be set in-game / using console with the following command;

`/auth setGlobalPassword <password> [singleUse]`

This will enable `enable-global-password` config boolean, as well as write it (hashed) in `technical.conf`.
The command also sets `single-use-global-password` to the value of `singleUse`. Without `singleUse`, the value is `false`.
A change of `single-use-global-password` needs a server restart.
