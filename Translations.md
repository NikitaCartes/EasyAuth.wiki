# Translations

Most EasyAuth messages are **translated server-side**, so each player sees them in their own
client language. This is configured in `config/EasyAuth/translation.conf`:

```hocon
enable-server-side-translation=true
default-language="en_us"
```

* `enable-server-side-translation` — when on, EasyAuth sends translatable messages and the client
  renders them in its language. When off, EasyAuth sends the text from the per-message `text`
  field in `translation.conf` (or the `default-language` if that field is empty).
* `default-language` — language used for messages that can't be client-translated, and as the
  fallback. Use a [Minecraft language code](https://minecraft.wiki/w/Language) such as `en_us`.

> **NeoForge:** server-side translation isn't available (no server-translations-api port), so
> NeoForge always uses the bundled fallback strings / `default-language`.

### Per-message overrides

Every message in `translation.conf` has a `text`, `enabled`, and `serverSide` field. Set a custom
`text` to override a message, set `enabled = false` to suppress it, or `serverSide = false` to
force your custom text instead of the client translation.

## Contributing a translation

Translation files live in
[`src/main/resources/data/easyauth/lang/`](https://github.com/NikitaCartes/EasyAuth/tree/HEAD/src/main/resources/data/easyauth/lang)
as **YAML** (e.g. `en_us.yml`). The structure is nested under `text.easyauth.*`:

```yaml
text:
  easyauth:
    password:
      enter: "§6Please enter your password!"
      incorrect: "§4Incorrect password!"
```

To add or improve a language:

1. Fork the repository.
2. Add or edit the file for your [language code](https://minecraft.wiki/w/Language) (e.g. `fr_fr.yml`).
3. Translate the strings (colour codes like `§6` and `%d`/`%s` placeholders must be kept).
4. Optionally add yourself to the contributors list in `README.md`.
5. Open a pull request.

Or just open an issue with your translation and it can be added for you.
