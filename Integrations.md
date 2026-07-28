# Integrations

EasyAuth detects several other mods automatically. EasyAuth records the detected mods in
`technical.conf`. EasyAuth manages that file, so do not edit it.

### LuckPerms *(Fabric and NeoForge)*

With LuckPerms installed, EasyAuth registers two **contexts** for permission rules, tracks and
conditions:

* `easyauth:authenticated`: `true` or `false`
* `easyauth:online_account`: `true` or `false`

NeoForge has no permissions API. On NeoForge, EasyAuth also uses LuckPerms to resolve its
[command permission nodes](Permissions). Without LuckPerms, NeoForge falls back to the vanilla op
levels.

### Permissions API *(Fabric)*

On Fabric, EasyAuth resolves the command [permission nodes](Permissions) through
[`fabric-permissions-api-v0`](https://github.com/lucko/fabric-permissions-api), which LuckPerms
and other mods provide. Without that API, Fabric falls back to the vanilla op levels.

### Floodgate *(Fabric)*

EasyAuth recognizes a Bedrock player who connects through
[Floodgate](https://github.com/GeyserMC/Floodgate) as a floodgate player. Two options apply:

* `floodgate-auto-login` (`main.conf`): Lets a Bedrock player skip the authentication
* `floodgate-bypass-regex` (`extended.conf`): Exempts a Bedrock player from the
  [username regex](Username-Restriction)

Floodgate has no NeoForge port, so both options have no effect on NeoForge.

### Vanish *(Fabric)*

With [Vanish](https://github.com/DrexHD/Vanish) installed and `vanish-until-auth=true`
(`main.conf`, the default), EasyAuth hides an unauthenticated player from every other player until
the login. Vanish has no NeoForge port.

### Carpet

EasyAuth recognizes a Carpet fake player (a bot) and skips the authentication flow for that
player.

> Server-side translation also depends on the platform. Server-side translation works on Fabric
> through server-translations-api. NeoForge has no port of that API and uses the bundled fallback
> strings. See [Translations](Translations).
