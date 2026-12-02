# Homarr Widgets

Eigene Widgets für Homarr 2.x im Format `homarr-custom-widget-v2`.
Vor der Bearbeitung die [README](README.md) lesen.

## Aufbau

- `widgets/<widget-name>/` enthält `<widget-name>.json`, `README.md` und `CHANGELOG.md`.
- `_template/` ist die Vorlage für neue Widgets.
- Ordner- und Dateinamen in Kleinbuchstaben mit Bindestrichen.
- Dokumentation und Commit-Inhalte beschreiben das Widget verständlich; die Doku ist auf Deutsch.

## Änderungen an Widgets

- Version nach [Semantic Versioning](https://semver.org/lang/de/) erhöhen.
- `CHANGELOG.md` des Widgets nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/) ergänzen.
- Version in der README des Widgets und in der Übersicht der [README](README.md) nachziehen.
- Neue Widgets zusätzlich in der README (Übersicht, Beschreibung, Konfiguration) und im
  [Changelog des Repos](CHANGELOG.md) eintragen.
- JSON-Dateien vor dem Commit auf gültige Syntax prüfen.

## Sicherheit

- Das Repo ist öffentlich.
- Keine Zugangsdaten, Tokens oder Schlüssel committen.
- Keine echten internen Adressen verwenden, nur Platzhalter wie `https://service.example.com`.

## Git und Homarr

- Git-Befehle immer in diesem Verzeichnis ausführen.
- Commit und Push nur auf ausdrückliche Anweisung.
- Änderungen am produktiven Homarr nur mit ausdrücklicher Freigabe.
