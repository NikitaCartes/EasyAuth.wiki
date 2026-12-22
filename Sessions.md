Since `1.3.3`, the mod supports player sessions. The option `session-timeout` in `main.conf` sets the timeout.  
The default value is `86400` seconds (24 hours). Set the option to `-1` to disable sessions completely.

## What are sessions?

To log in every time is tiresome. Thus, when a player joins the server, the mod compares the last and the current IP address of the player.
If the IP address is the same and the session has not expired yet, the player is logged in automatically.

EasyAuth saves the IP address at each login or registration.
The session time counts from the last login, registration or leave of the authenticated player.
`/logout` ends the session.
`session-timeout` has no effect in contested and displaced sessions, see [Premium nickname migration](Premium-nickname-migration).

The video below shows an example.

[[img/session_showcase.gif|Cannot load gif.]]
