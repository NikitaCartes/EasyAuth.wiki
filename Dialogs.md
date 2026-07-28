# Dialog windows (GUI)

On **Minecraft 1.21.6 and newer**, EasyAuth shows native server-side **Dialog windows**. A player
gets a window with password fields and buttons instead of a request to type a command, and
EasyAuth runs the matching command for the player. On an older version, EasyAuth falls back to the
chat-command prompt automatically. There is nothing else to configure.

`dialogs.conf` controls the windows:

| Option                    | Default | Description                                                                                                                                        |
|---------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled`                 | `true`  | Master switch. Set to `false` to force chat commands everywhere.                                                                                      |
| `login`                   | `true`  | Show the login window to a registered player on join.                                                                                                 |
| `register`                | `true`  | Show the registration window to a new player on join.                                                                                                 |
| `account`                 | `true`  | `/account` opens the account menu window.                                                                                                             |
| `admin`                   | `true`  | `/auth` opens the admin panel window.                                                                                                                 |
| `can-close-with-escape`   | `false` | Allow the ESC key to dismiss the login window and the registration window. With `true`, a player can close the prompt and stay unauthenticated. Keep `false`. |
| `allow-datapack-override` | `true`  | Let a datapack replace a built-in window. See below.                                                                                                  |

### The windows

* **Login and Register**: Appear on join. A player who prefers the chat prompt runs
  `/account dialog false`
* **Account menu** (`/account`): Change the password, delete the account, mark the account online,
  change the settings (session length and window toggle), enable or disable
  [two-factor authentication](Two-Factor-Auth), log out
* **Two-factor authentication**: The login window adds a second field for the 6-digit code when
  the account has two-factor authentication. The account menu holds the setup window (link and
  secret) and the disable window
* **Admin panel** (`/auth`): One button for each admin action. The panel shows only the actions
  that the player has [permission](Permissions) for. A destructive action, such as remove, set
  UUID or clear UUID, asks for a confirmation

### Overriding a window with a datapack

With `allow-datapack-override=true`, a datapack can register a dialog under a matching id.
EasyAuth then shows that custom layout instead of the built-in one. EasyAuth reads only the
**submit action id** and the **input keys**. The rest of the layout is free.

Window ids: `easyauth:login`, `easyauth:register`, `easyauth:account`,
`easyauth:change_password_form`, `easyauth:unregister_form`, `easyauth:account_online_form`,
`easyauth:settings_form`, `easyauth:otp_setup_form`, `easyauth:otp_disable_form`,
`easyauth:admin`, and `easyauth:admin_form/<action>`.

Input keys that EasyAuth reads: `password`, `password_confirm`, `global_password`, `old_password`,
`new_password`, `otp`, `otp_code`, `username`, `uuid`, `single_use`, `session_timeout`,
`show_login_dialog`.

> The text inside a window comes from the [translation](Translations) system, from the `dialog.*`
> keys. The text follows the client language of the player.
