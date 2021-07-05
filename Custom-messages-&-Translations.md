# Translations
PunishControl can easily be translated into multiple languages. We distinguish between the translations of menus and the translation of the plugin itself.

## Localization
Main localization of PunishControl, used for example in commands.
> The lang folder is found in: <br>
> plugins/PunishControl/lang

**Available languages**
| Locale | File | Translation | Availability
|:-:|---|---|---|
| English | en.properties | Native | Available |
| German | de.properties | Auto-generated, limited quality | Available |
| French | fr.properties | Auto-generated, limited quality | Available |
| Spanish | es.properties | Auto-generated, limited quality | Available |
| Italien | it.properties | Auto-generated, limited quality | Unavailable |
| Japanese | ja.properties | Auto-generated, limited quality | Unavailable |
| Dutch | nl.properties | Auto-generated, limited quality | Unavailable |
| Polish | nl.properties | Auto-generated, limited quality | Unavailable |
| Portuguese | pt.properties | Auto-generated, limited quality | Unavailable |
| Russish | ru.properties | Auto-generated, limited quality | Unavailable |
| Chinese | zh.properties | Auto-generated, limited quality | Unavailable |

**Editing messages**

You can edit the messages in a .properties right away. Changes won't be overridden.
![](https://i.imgur.com/n61jw7d.png)

**Message formats**

Messages containing < or > are represented using the MiniMessage format. Their keys usually start with `comp` or `dynamic.comp`.
HEX colors are supported, Click & hover events can be added.
Learn more here: https://docs.adventure.kyori.net/minimessage

![Example mini message](https://i.imgur.com/Ohixf2Y.png)


## Menus
Additional localization for menus. Can be found in the config files of the menus.
> The menu folder is found in: <br>
> plugins/PunishControl/lang

**Available languages**
| Locale | File | Translation | Availability
|:-:|---|---|---|
| English | en.properties | Native | Available |
| German | de.properties | Native | Available |

```json
    "punishments": {
      "itemType": "CHEST",
      "displayName": {
        "en": "§b§lBrowse Punishments",
        "de": "§b§lDurchsuche Bestrafungen",
        "locale-code-here": "Some translation"
      },
      "lore": {
        "en": [
          "",
          "§7Click here to show punishments"
        ],
        "de": [
          "",
          "§7Alle Bestrafungen durchsuchen"
        ],
        "locale-code-here": [
          "Some translations"
        ]
      },
      "amount": 1,
      "actionHandler": "Punishments",
      "actionArguments": [],
      "slots": [
        31
      ]
    }
```