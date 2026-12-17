Starting from `1.3.3`, mod support player sessions. The timeout can be edited in config, under the name `session-timeout` in `main.conf`.  
Default value is `86400` (seconds, 24 hours). Set the option to `-1` to disable sessions completely.

## What are sessions?

Logging in every time can be a bit painful, so mod checks last and current player ip when player joins the server.
If ip is the same and the session has not expired yet, player is logged in automatically.

The video below is showing the example

[[img/session_showcase.gif|Cannot load gif.]]