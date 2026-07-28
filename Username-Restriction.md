# Username restriction

On an offline-mode server, any player can select any username, including a username with
characters that Minecraft normally forbids. A valid Minecraft username uses only these characters:

```
abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_
```

EasyAuth validates the username of a joining player against a regex in `extended.conf`:

```hocon
username-regexp="^[a-zA-Z0-9_]{3,16}$"
```

EasyAuth rejects a player whose name does not match the regex. A stricter regex and a looser regex
are both possible. Test a regex at [debuggex.com](https://www.debuggex.com/r/xyvBEeM7LPnFlNit).

### Floodgate exception

The name of a Bedrock player from [Floodgate](Integrations) often contains a prefix or a character
that fails the regex. `floodgate-bypass-regex=true` (the default) exempts a Bedrock player from
the regex.

### Case sensitivity

EasyAuth rejects a name that is already registered in a different case. Set
`allow-case-insensitive-username=true` to accept such a name.
