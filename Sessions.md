Since `1.3.3`, the mod supports player sessions. The option `sessionTimeoutTime` in the config sets the timeout.  
The default value is `3600` seconds. Set the option to `-1` to disable sessions completely.

## What are sessions?

To log in every time is tiresome. Thus, when a player joins the server, the mod compares the last and the current IP address of the player.
If the IP address is the same and the session has not expired yet, the player is logged in automatically.

The video below shows an example.

[[img/session_showcase.gif|Cannot load gif.]]