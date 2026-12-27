# assets

Öffentliche Assets (Icons etc.) für meine Projekte.

Dieses Repo ist **öffentlich**, damit die Dateien per `raw`-URL ohne
Anmeldung erreichbar sind (z. B. für Unraid-Container-Icons). Es enthält
**keinen Code und keine Secrets** – nur statische Bilder o. Ä.

## Struktur

Ein Unterordner pro Projekt:

```
<projekt>/icon.png
```

## Verwendung (raw-URL)

```
https://raw.githubusercontent.com/tatec22/assets/main/<projekt>/icon.png
```

### Vorhandene Icons

| Projekt        | Datei                     | URL                                                                       |
|----------------|---------------------------|---------------------------------------------------------------------------|
| CleverTanken   | `clevertanken/icon.png`   | <https://raw.githubusercontent.com/tatec22/assets/main/clevertanken/icon.png> |
| ABK            | `abk/icon.png`            | <https://raw.githubusercontent.com/tatec22/assets/main/abk/icon.png>          |
| Blitzer        | `blitzer/icon.png`        | <https://raw.githubusercontent.com/tatec22/assets/main/blitzer/icon.png>      |
| Familienfinanzen | `familienfinanzen/icon.png` | <https://raw.githubusercontent.com/tatec22/assets/main/familienfinanzen/icon.png> |
| MetaCrawler    | `metacrawler/icon.png`    | <https://raw.githubusercontent.com/tatec22/assets/main/metacrawler/icon.png>  |

## Neues Icon hinzufügen

1. Ordner `<projekt>/` anlegen und `icon.png` ablegen (quadratisch, z. B. 512×512 PNG).
2. Committen und pushen.
3. Im Ziel-Projekt die raw-URL verwenden (z. B. im Unraid-Template als `<Icon>`).
