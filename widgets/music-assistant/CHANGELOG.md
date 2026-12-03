# Changelog – Music Assistant

Alle nennenswerten Änderungen an diesem Widget werden in dieser Datei dokumentiert.

Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
die Versionierung an [Semantic Versioning](https://semver.org/lang/de/).

## [1.2.0] – 2026-12-03

### Geändert
- Suche und Radio: Ein Klick auf den Eintrag spielt ihn ab. Der Button *Abspielen* entfällt dort.

## [1.1.2] – 2026-12-03

### Behoben
- Warnung *'Avatar.src' contains an unsafe URL*: Einträge ohne passendes Cover übergeben kein `src` mehr. Auslöser war der leere Wert, nicht `http://` wie unter 1.0.1 beschrieben.

## [1.1.1] – 2026-11-27

### Behoben
- Die Steuer-Buttons zeigen jetzt Icons (Pfeile für Zurück/Weiter, Play/Pause, Stop, Lautsprecher mit − und +). Die `icon`-Eigenschaft von `ActionButton` wurde nicht angezeigt; die Icons stecken jetzt als `TablerIcon` im Button.

### Geändert
- Kompakter: kleineres Cover, kein Rahmen, alle Steuerelemente samt Lautstärkebalken und ⟳ in einer Zeile, kleine Buttons.

## [1.1.0] – 2026-11-27

### Geändert
- Player-Optik: „Jetzt läuft“ als Karte mit größerem Cover.
- Steuerung nur noch mit Icons wie bei einem Player: Zurück, großer runder Play/Pause-Button (zeigt Pause, wenn Musik läuft), Weiter, Stop. Tooltips nennen die Funktion.
- Lautstärke als Balken zwischen Leiser- und Lauter-Icon, mit Prozentanzeige.

## [1.0.1] – 2026-11-27

### Behoben
- Warnung *'Avatar.src' contains an unsafe URL*: Homarr blockiert Bilder über `http://`. Cover werden nur noch über `https://` geladen, sonst erscheint ♪.

## [1.0.0] – 2026-11-27

### Hinzugefügt
- Erste Version: Anbindung an die HTTP-API von Music Assistant (ab 2.7) mit Token.
- Jetzt läuft: Cover, Titel, Interpret, Album, Status und Lautstärke des gewählten Players.
- Steuerung: Zurück, Play/Pause, Stop, Weiter, Leiser, Lauter.
- Tabs: Suche, Playlists, Favoriten, Radio und Warteschlange (nächste 10 Titel). ▶ spielt einen Eintrag sofort ab.
- Player-Auswahl in den Einstellungen der Kachel. Die Liste kommt aus Music Assistant.
