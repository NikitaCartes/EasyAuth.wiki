# Integrations

EasyAuth detects and works with several other mods automatically. EasyAuth records detected mods
in `technical.conf` (EasyAuth manages this file, don't edit).

### LuckPerms *(Fabric & NeoForge)*

When LuckPerms is installed, EasyAuth registers two **contexts** you can use in permission rules,
tracks, and conditions:

* `easyauth:authenticated`: `true`/`false`
* `easyauth:online_account`: `true`/`false`

On **NeoForge** (which has no permissions API), EasyAuth also uses LuckPerms to resolve its
[command permission nodes](Permissions). Without LuckPerms, NeoForge falls back to vanilla op
levels.

### Permissions API *(Fabric)*

On Fabric, EasyAuth resolves command [permission nodes](Permissions) through
[`fabric-permissions-api-v0`](https://github.com/lucko/fabric-permissions-api) (which LuckPerms
and others use). Without it, Fabric falls back to vanilla op levels.

### Floodgate *(Fabric)*

EasyAuth recognizes Bedrock players connecting through
[Floodgate](https://github.com/GeyserMC/Floodgate) as floodgate players. Related options:

* `floodgate-auto-login` (`main.conf`): let Bedrock players skip authentication.
* `floodgate-bypass-regex` (`extended.conf`): exempt them from the [username regex](Username-Restriction).

Floodgate has no NeoForge port, so these have no effect there.

### Vanish *(Fabric)*

With [Vanish](https://github.com/DrexHD/Vanish) installed and `vanish-until-auth=true`
(`main.conf`, default), EasyAuth hides unauthenticated players from everyone else until they log in.
No NeoForge port.

### Carpet

EasyAuth recognizes Carpet fake players (bots) and skips the authentication flow for them.

> **Server-side translation** also depends on the platform: it works on Fabric (via
> server-translations-api) but not on NeoForge, which uses the bundled fallback strings instead.
> See [Translations](Translations).
