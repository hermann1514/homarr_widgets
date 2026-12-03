# Music Assistant

<img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/music-assistant.svg" alt="Music Assistant" width="48" align="right" />

Steuert einen Player von [Music Assistant](https://www.music-assistant.io) direkt von deinem Homarr-Board: Musik suchen, abspielen, pausieren, stoppen und die Warteschlange ansehen.

**Datei:** [`music-assistant.json`](music-assistant.json) · **Version:** 1.2.0 · [Changelog](CHANGELOG.md)

## Funktionen

- **Jetzt läuft:** Cover, Titel, Interpret, Album, Status (spielt/pausiert/aus) und Lautstärke.
- **Steuerung wie bei einem Player** in einer Zeile: ⏮ Zurück · ⏯ Play/Pause (wechselt zwischen Play und Pause) · ⏭ Weiter · ⏹ Stop · Lautsprecher − Leiser · Lautstärkebalken · Lautsprecher + Lauter · ⟳ Aktualisieren.
- **Suche:** Titel, Alben, Künstler, Playlists und Radiosender in allen Music-Assistant-Quellen. Ein Klick auf den Treffer spielt ihn sofort ab.
- **Playlists, Favoriten, Radio:** Schnellzugriff auf die Bibliothek von Music Assistant. Playlists und Favoriten startet ▶, Radiosender ein Klick auf den Eintrag.
- **Warteschlange:** der aktuelle Titel und die nächsten 10 Titel.

```text
┌───────────────────────────────────────────────┐
│ [Cover] Bohemian Rhapsody                     │
│         Queen · A Night at the Opera          │
│         (spielt) Wohnzimmer                   │
│ ⏮ (⏸) ⏭ ⏹  🔈− ━━━━━━━━━━━━ 🔊+  35 %  ⟳    │
├───────────────────────────────────────────────┤
│ Suche | Playlists | Favoriten | Radio | Queue │
│ [Titel, Album, Künstler …          ] [Suchen] │
│ Titel                                         │
│ [♪] Under Pressure   Queen, David Bowie       │
│ [♪] Radio Ga Ga      Queen                    │
└───────────────────────────────────────────────┘
```

## Voraussetzungen

- **Homarr 2.x** mit Unterstützung für Custom Widgets
- **Music Assistant 2.7 oder neuer**, vom Homarr-Server aus erreichbar (Standard-Port `8095`)
- Ein **Token** aus Music Assistant: *Einstellungen → Profil → Long-lived access tokens*

## Einrichtung

1. **Importieren:** In Homarr *Benutzerdefinierte Widgets → Import* wählen und [`music-assistant.json`](music-assistant.json) unverändert hochladen.
2. **Quelle einrichten:** Beim Widget *⋯ → Quellen konfigurieren* öffnen und eintragen:
   - **Adresse** des Music-Assistant-Servers ohne `/` am Ende, z. B. `http://192.168.1.10:8095`
   - **Authentifizierung** *Bearer* und das **Token**
3. **Aufs Board legen** und in den Einstellungen der Kachel den **Player** auswählen. Die Liste kommt direkt aus Music Assistant.

Für mehrere Player legst du das Widget mehrmals aufs Board, jeweils mit einem anderen Player.

## Einstellungen

| Einstellung | Bedeutung | Standard |
|---|---|---|
| Player | Welcher Player gesteuert wird | – |
| Einträge in Playlists, Favoriten, Radio *(erweitert)* | Höchstzahl der Einträge in den Bibliotheks-Tabs | `20` |

## Anpassen

| Was | Wo in der JSON-Datei | Standard |
|---|---|---|
| Treffer pro Kategorie in der Suche | `requests.search.body.args.limit` | `8` |
| Gesuchte Kategorien | `requests.search.body.args.media_types` | Titel, Alben, Künstler, Playlists, Radio |
| Wie ein Klick bzw. ▶ abspielt | `requests.playMedia.body.args.option`: `play` (sofort, Warteschlange bleibt), `replace` (Warteschlange ersetzen), `next` (als Nächstes), `add` (hinten anhängen) | `play` |
| Länge der Warteschlange | `requests.queueItems.body.args.limit` | `10` |
| Wer steuern darf | `permission` bei den Actions. `view` erlaubt es allen Board-Nutzern; ohne den Eintrag sind Bearbeitungsrechte nötig | `view` |

## Gut zu wissen

- **Keine Live-Aktualisierung:** Homarr-Widgets können nur HTTP, nicht den WebSocket von Music Assistant. „Jetzt läuft“ aktualisiert sich nach jedem Klick auf einen Steuer-Button und über ⟳, aber nicht von selbst, wenn ein Titel wechselt.
- **Suche erst nach Klick:** Damit nicht bei jedem Tastendruck gesucht wird, startet die Suche erst mit dem Button *Suchen*.
- **Cover nur über `https://`:** Das Widget lädt nur Cover mit `https://`-Adresse, weil Browser Bilder über `http://` auf einem HTTPS-Dashboard oft blockieren. Sonst erscheint ♪. Damit die Cover aus Music Assistant erscheinen, Music Assistant über HTTPS erreichbar machen, z. B. per Reverse Proxy, und diese Adresse in Music Assistant als Basis-URL des Webservers eintragen. Die eingebauten Playlists haben keine vollständige Bildadresse und zeigen immer ♪.
- **Fehlermeldungen:** Erscheint *401*, ist das Token falsch oder abgelaufen. Erscheint *400* bei einem Befehl, kennt deine Music-Assistant-Version ihn evtl. anders. Die Befehle deiner Version stehen unter `http://<music-assistant>:8095/api-docs`.

---

[← Zurück zur Übersicht](../../README.md) · Lizenz: siehe [LICENSE](../../LICENSE)
