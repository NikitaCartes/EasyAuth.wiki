# Username restriction

On an offline-mode server, anyone can pick any username, including ones with characters Minecraft
normally forbids. Valid Minecraft usernames use only:

```
abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_
```

EasyAuth validates joining usernames against a regex set in `extended.conf`:

```hocon
username-regexp="^[a-zA-Z0-9_]{3,16}$"
```

Players whose name doesn't match are rejected. You can tighten or loosen this — test your regex
at [debuggex.com](https://www.debuggex.com/r/xyvBEeM7LPnFlNit).

### Floodgate exception

Bedrock players (via [Floodgate](Integrations)) often have names with characters or prefixes that
fail the regex. Set `floodgate-bypass-regex=true` (the default) to let them through.

### Case sensitivity

By default a name already registered in a different case is rejected. Set
`allow-case-insensitive-username=true` to allow it.
