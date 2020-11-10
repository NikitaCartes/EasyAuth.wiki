# AuthConfig

SimpleAuth provides a [config file](https://samolego.github.io/SimpleAuth/org/samo_lego/simpleauth/storage/AuthConfig.html) for mod. It can be located in `mods/SimpleAuth/config.json` and supports online reloading as well (while the server is running). This can be done via built-in `/reload` command (this reloads data packs as well!) or via custom command `/auth reload`.


## Structure
* [Main part](https://samolego.github.io/SimpleAuth/org/samo_lego/simpleauth/storage/AuthConfig.MainConfig.html#allowEntityInteract)
    * Features are stable, change them as you want
    * Example: Changing [kick time](https://samolego.github.io/SimpleAuth/org/samo_lego/simpleauth/storage/AuthConfig.MainConfig.html#kickTime) to `20` will give players 20 seconds to register / login
* [Language part](https://github.com/samolego/SimpleAuth/wiki/Translations)
    * Many thanks to all the contributors! Without their help, mod would support only one language ...
    * You can copy the values from the [translations](https://github.com/samolego/SimpleAuth/tree/translations) branch
* [Experimental part](https://samolego.github.io/SimpleAuth/org/samo_lego/simpleauth/storage/AuthConfig.ExperimentalConfig.html#allowBlockPunch)
    * Values here should in most cases be left untouched **or** they might still contain *some* bugs
    * Example: enabling a different [hashing algorithm](https://github.com/samolego/SimpleAuth/wiki/GLIBC-problems) is not needed for most users
    * Example 2: toggling [item dropping](https://samolego.github.io/SimpleAuth/org/samo_lego/simpleauth/storage/AuthConfig.ExperimentalConfig.html#allowItemDrop) to `true` will allow players who are not authenticated to still drop items from inventory. Being near fire / lava can then cause item destruction without the presence of original account owner