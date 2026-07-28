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

EasyAuth rejects players whose name doesn't match. You can tighten or loosen this. Test your
regex at [debuggex.com](https://www.debuggex.com/r/xyvBEeM7LPnFlNit).

### Floodgate exception

Bedrock players (via [Floodgate](Integrations)) often have names with characters or prefixes that
fail the regex. Set `floodgate-bypass-regex=true` (the default) to let them through.

### Case sensitivity

By default EasyAuth rejects a name already registered in a different case. Set
`allow-case-insensitive-username=true` to allow it.
