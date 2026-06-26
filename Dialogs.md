# Dialog windows (GUI)

On **Minecraft 1.21.6 and newer**, EasyAuth shows native server-side **Dialog** windows instead
of asking players to type commands. Players get a window with password fields and buttons; the
mod runs the matching command for them. On older versions EasyAuth automatically falls back to 
the chat-command prompt — nothing else to configure.

Dialogs are configured in `dialogs.conf`:

| Option                    | Default  | Description                                                                                                                                  |
|---------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled`                 | `true`   | Master switch. Turn off to force chat commands everywhere.                                                                                   |
| `login`                   | `true`   | Show the login window to registered players on join.                                                                                         |
| `register`                | `true`   | Show the registration window to new players on join.                                                                                         |
| `account`                 | `true`   | `/account` opens the account menu window.                                                                                                    |
| `admin`                   | `true`   | `/auth` opens the admin panel window.                                                                                                        |
| `can-close-with-escape`   | `false`  | Allow dismissing the login/register window with ESC. Keep `false`, otherwise a player could close the prompt and stay stuck unauthenticated. |
| `allow-datapack-override` | `true`   | Let a datapack replace any built-in window (see below).                                                                                      |

### The windows

* **Login / Register** — shown automatically on join. A player can opt out with
  `/account dialog false` to get the chat prompt instead.
* **Account menu** (`/account`) — change password, delete account, mark online, settings
  (session length + dialog toggle), enable/disable [two-factor auth](Two-Factor-Auth), log out.
* **Two-factor auth** — the login window adds a second field for the 6-digit code when the
  account has 2FA; the account menu has setup (link + secret) and disable windows.
* **Admin panel** (`/auth`) — buttons for every admin action; only the actions the player has
  [permission](Permissions) for are shown. Destructive actions (remove, set/clear UUID) ask for
  confirmation.

### Overriding windows with a datapack

With `allow-datapack-override=true`, if a datapack registers a dialog under the matching id,
EasyAuth shows that custom layout instead of the built-in one. EasyAuth only relies on the
**submit action id** and the **input keys** — your layout is otherwise free.

Window ids: `easyauth:login`, `easyauth:register`, `easyauth:account`,
`easyauth:change_password_form`, `easyauth:unregister_form`, `easyauth:account_online_form`,
`easyauth:settings_form`, `easyauth:otp_setup_form`, `easyauth:otp_disable_form`,
`easyauth:admin`, and `easyauth:admin_form/<action>`.

Input keys EasyAuth reads: `password`, `password_confirm`, `global_password`, `old_password`,
`new_password`, `otp`, `otp_code`, `username`, `uuid`, `single_use`, `session_timeout`, `show_login_dialog`.

> Wording inside the windows comes from the [translation](Translations) system (`dialog.*` keys),
> so it follows the player's client language.
