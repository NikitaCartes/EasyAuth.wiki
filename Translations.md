# Translations

EasyAuth translates most messages server-side, so each player sees a message in the client
language of that player. `config/EasyAuth/translation.conf` holds the configuration:

```hocon
enable-server-side-translation=true
default-language="en_us"
```

* `enable-server-side-translation`: With `true`, EasyAuth sends a translatable message, and the
  client renders the message in its own language. With `false`, EasyAuth sends the text from the
  `text` field of that message in `translation.conf`. An empty `text` field falls back to
  `default-language`
* `default-language`: The language for a message that the client cannot translate, and the general
  fallback. Use a [Minecraft language code](https://minecraft.wiki/w/Language) such as `en_us`

> **NeoForge:** server-side translation is not available, because server-translations-api has no
> NeoForge port. NeoForge always uses the bundled fallback strings or `default-language`.

### Per-message overrides

Every message in `translation.conf` has a `text` field, an `enabled` field and a `serverSide`
field:

* A custom `text` replaces the message
* `enabled = false` suppresses the message
* `serverSide = false` forces the custom text instead of the client translation

## Contributing a translation

The translation files live in
[`src/main/resources/data/easyauth/lang/`](https://github.com/NikitaCartes/EasyAuth/tree/HEAD/src/main/resources/data/easyauth/lang)
as **YAML**, one file for each language, such as `en_us.yml`. The structure is nested under
`text.easyauth.*`:

```yaml
text:
  easyauth:
    password:
      enter: "§6Please enter your password!"
      incorrect: "§4Incorrect password!"
```

To add a language, or to improve a language:

1. Fork the repository.
2. Add or edit the file for the [language code](https://minecraft.wiki/w/Language), `fr_fr.yml`
   for example.
3. Translate the strings. Keep the color codes, such as `§6`, and the placeholders `%d` and `%s`.
4. Add a line to the contributors list in `README.md`. This step is optional.
5. Open a pull request.

An issue that contains the translation text also works. A maintainer can then add the file.
