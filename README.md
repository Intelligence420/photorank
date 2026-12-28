<p align="center">
  <img src="bilder/icon.png" width="128" alt="PhotoRank">
</p>

# PhotoRank

**Bilder sichten, bewerten und ordnen auf dem Mac – direkt in der Apple-Fotos-Mediathek oder in
einem gewöhnlichen Ordner.**

PhotoRank ist eine Lightroom-artige Bildverwaltung ohne eigenen Katalog. Es öffnet eine
Fotos-Mediathek (`.photoslibrary`) oder einen Ordner mit Bildern, und die Bilder bleiben, wo sie
sind. Sterne, Markierungen, eigene Ordner und Stapel liegen in einem kleinen Zusatzordner **in der
Quelle** und reisen mit ihr mit.

![PhotoRank: links die Seitenleiste mit Ordnern und Bewertungsfächern, rechts die Übersicht nach Aufnahmetag](bilder/uebersicht.png)

<sub>Die Motive in den Beispielbildern sind gezeichnete Demo-Bilder.</sub>

## Was PhotoRank kann

- **Zwei Arten von Quellen.** Eine Apple-Fotos-Mediathek mit ihren Alben, Favoriten und
  Bearbeitungen, oder ein beliebiger Ordner, auch auf einer externen Platte.
- **Schnell bewerten.** 0 bis 5 Sterne, Pick und Reject mit je einer Taste, für ein Bild oder die
  ganze Auswahl. Die Seitenleiste hält ein Fach je Bewertung bereit, dazu „Ohne Bewertung“ als
  Arbeitsliste.
- **Eigene Ordner.** Ein Ordnerbaum, der vom Dateisystem unabhängig ist. Ein Bild darf in mehreren
  Ordnern liegen. Unterordner einer Ordnerquelle übernimmt PhotoRank beim Öffnen, ohne auf der
  Platte etwas zu bewegen. In einer Mediathek erscheint der Baum auf Wunsch als Alben in der
  Fotos-App (**Ordner → Alle Ordner in Fotos spiegeln**).
- **Lupe mit Filmstreifen.** Einzelbildansicht mit Metadaten und Zoom bis auf den einzelnen
  Bildpunkt, auch bei sehr großen Dateien.
- **RAW und JPEG als ein Bild.** `DSC_0001.JPG` und `DSC_0001.DNG` sind eine Kachel. Welche
  Fassung gilt, lässt sich je Bild, je Ordner oder für die ganze Quelle festlegen.
- **Import von der Speicherkarte**, Fotos wie Videos, mit Erkennung dessen, was schon importiert
  ist, und einem vorsichtigen „Karte leeren“.
- **Löschen mit Netz.** Ein Papierkorb mit Wiederherstellen und eine Löschsperre für Bilder, die
  auf keinen Fall verschwinden dürfen.
- **Bearbeiten in anderen Programmen.** PhotoRank gibt das Bild an ein Bearbeitungsprogramm und
  holt das Ergebnis von selbst zurück. „Zurück zum Original“ geht jederzeit.
- **Stapel.** Panorama-Reihen und Timelapses werden zu einer Kachel.
- **Exportieren und Teilen** als JPEG, HEIC, TIFF, PNG oder unverändertes Original.
- **Duplikate finden** über den Inhalt der Dateien, nicht über den Namen.
- **Jede Änderung ist widerrufbar** (⌘Z), und lange Vorgänge zeigen Fortschritt und Restzeit.

Die Oberfläche gibt es auf Deutsch und Englisch.

## Installieren

**Voraussetzungen:** macOS 26 oder neuer, Mac mit Apple-Chip.

*Die erste Version ist noch nicht veröffentlicht.*

1. Auf der Seite **[Releases](https://github.com/Intelligence420/photorank/releases/latest)** die
   Datei `PhotoRank-<Version>.dmg` herunterladen.
2. Die DMG-Datei öffnen und **PhotoRank** in den Ordner **Programme** ziehen.
3. PhotoRank aus „Programme“ starten und einmal freigeben, siehe den nächsten Abschnitt.

### Beim ersten Start: „Dennoch öffnen“

PhotoRank ist nicht mit einer Apple-Entwickler-ID signiert und nicht von Apple beglaubigt. macOS
öffnet eine solche App aus dem Internet nicht per Doppelklick, sondern verlangt eine ausdrückliche
Freigabe. Das ist bei Apps, die ohne Apple-Entwicklerkonto außerhalb des App Store verteilt
werden, der normale Weg und nur **einmal je Version** nötig.

1. PhotoRank doppelklicken. macOS meldet **„PhotoRank“ nicht geöffnet**: „Apple konnte nicht
   überprüfen, ob „PhotoRank“ frei von Schadsoftware ist …“. Die Meldung schließen, **nicht** „In
   den Papierkorb legen“ wählen.
2. **Systemeinstellungen → Datenschutz & Sicherheit** öffnen und nach unten zum Abschnitt
   „Sicherheit“ gehen. Dort steht: *„PhotoRank“ wurde blockiert, um deinen Mac zu schützen.*
   Daneben auf **Dennoch öffnen** klicken.
3. Die Rückfrage noch einmal mit **Dennoch öffnen** bestätigen und mit Touch ID oder Passwort
   freigeben.

Danach startet PhotoRank wie jede andere App. Wer lieber das Terminal nimmt, erreicht dasselbe mit
einem Befehl:

```bash
xattr -dr com.apple.quarantine /Applications/PhotoRank.app
```

### Wonach macOS noch fragt

| Frage | Wann | Wofür |
|---|---|---|
| Zugriff auf **Fotos** | beim Öffnen einer Mediathek | Bilder, Alben und Bearbeitungen lesen. Bitte den **vollen Zugriff** erlauben |
| Zugriff auf **Wechselmedien** | beim Einstecken einer Speicherkarte | Import |
| **Fotos** steuern | bei „In Fotos zeigen“ | die Fotos-App bitten, ein Bild anzuzeigen |
| **Touch ID** oder Passwort | beim Öffnen des Papierkorbs | gelöschte Bilder liegen verschlossen |

### Aktualisieren

Die neue DMG-Datei laden und die App in „Programme“ ersetzen. Weil die App keine feste
Entwickler-Signatur trägt, hält macOS jede Version für eine neue App: „Dennoch öffnen“ und die
Frage nach dem Fotos-Zugriff kommen dann noch einmal, und beim ersten Öffnen des Papierkorbs kann
macOS nach dem Schlüsselbund-Passwort fragen. Bewertungen und Ordner sind davon nicht berührt, sie
liegen in der Quelle.

## Erste Schritte

1. **Quelle öffnen** (⇧⌘O): eine `.photoslibrary` oder einen Ordner wählen. PhotoRank merkt sich
   die Quellen unter **Mediathek → Zuletzt benutzt**.
2. **Durchgehen und bewerten:** mit den Pfeiltasten von Bild zu Bild, mit **0–5** Sterne
   vergeben, **P** für Pick, **X** für Reject. Die Leertaste öffnet die Lupe.
3. **Filtern:** oben in der Leiste nach Sternen, Picks, Rejects oder Unbewertetem, oder links ein
   Fach in der Seitenleiste anklicken.
4. **Einsortieren:** mit ⇧⌘N einen Ordner anlegen und Bilder hineinziehen, oder per Rechtsklick
   **In Ordner verschieben** und **Zu Ordner hinzufügen**. Ordner lassen sich durch Ziehen
   umsortieren und ineinander legen.

## So sieht es aus

### Kacheln

![Fünf Kacheln mit Sternen, Fahnen, Schlüssel und Stapelzeichen](bilder/kacheln.png)

| Zeichen | Bedeutung |
|---|---|
| **4★** unten links | die Sterne |
| grüne Fahne oben rechts | Pick. Eine rote Fahne ist ein Reject |
| gelber Schlüssel am rechten Rand | gegen Löschen gesperrt (Taste **L**) |
| Zeichen unten rechts | ein Stapel: mehrere Bilder, eine Kachel |
| **RAW** oder **JPEG + RAW** oben links | welche Fassungen es von dem Bild gibt |

Ein Befehl auf einer Stapelkachel wirkt auf alle Bilder des Stapels.

### Seitenleiste

<img src="bilder/seitenleiste.png" align="right" width="200" alt="Die Seitenleiste">

- **Kopf:** die geöffnete Quelle und ihre Art.
- **Bibliothek:** „Alle Medien“, darunter „Alle Bilder“ und „Alle Videos“, und „Ohne Ordner“ für
  alles, was noch nicht einsortiert ist.
- **Ordner:** der eigene Ordnerbaum. Das **+** legt einen Ordner an.
- **Sonstige:** Picks, Rejects, ein Fach je Sternzahl, „Ohne Bewertung“ und „Zuletzt gelöscht“.
- **Import:** erscheint, sobald eine Speicherkarte steckt.

Die Zahl neben einer Zeile sagt, wie viele Kacheln nach dem Anklicken zu sehen sind. Ein Stapel
zählt dabei als eine.

### Lupe

Leertaste oder Doppelklick öffnen die Einzelbildansicht: oben das Bild, darunter die
Metadatenleiste (Kamera, Objektiv, Belichtung, Maße, Ort) und der Filmstreifen mit den Nachbarn.
←/→ blättern, ⏎ wechselt zwischen eingepasst und höchster Vergrößerung, ⌘1 zeigt 1:1, ⎋ schließt.
Bewerten, Sperren und Löschen funktionieren hier wie in der Übersicht. Bei einem bearbeiteten Bild
stellt der Knopf **Original** die Bearbeitung dem unbearbeiteten Original gegenüber, nebeneinander
oder mit einem Schieber (wählbar in den Einstellungen unter „Bildvergleich“).

<img src="bilder/lupe.png" width="560" alt="Die Lupe: oben die Leiste mit Sternen, Fahnen, Schlüssel und Zoom, in der Mitte das Bild, darunter Metadaten und Filmstreifen">

<br clear="right">

### Import von der Speicherkarte

Steckt eine Karte mit Kamerabildern, erscheint sie links unter **Import**. Der Reiter zeigt, was
auf der Karte liegt, getrennt nach Neuem und **Bereits importiert**, und importiert die Auswahl
oder alles. In einen Ordner legt PhotoRank nach Aufnahmetag ab (`2026/2026-08-15/`), in eine
Mediathek als gewöhnliche Aufnahme. RAW+JPEG-Paare bleiben zusammen. Für alles, was keine Karte ist,
gibt es **Ablage → Medien importieren …** (⇧⌘I).

![Der Import-Reiter einer Speicherkarte: oben die neuen Bilder, darunter die bereits importierten](bilder/import.png)

Die Karte bleibt unangetastet, außer mit dem Haken **Nach dem Import löschen** oder dem Knopf
**Karte leeren …**. Beide löschen nach einer Rückfrage nur Dateien, deren Kopie in der Quelle
nachgewiesen ist. Im Zweifel bleibt die Datei auf der Karte.

### Löschen und Papierkorb

**⌫** löscht mit Rückfrage, **⌘⌫** ohne. Weg ist damit noch nichts:

- **Ordner:** die Bilder wandern in einen verschlüsselten Papierkorb im Ordner selbst und bleiben
  dort 30 Tage (einstellbar).
- **Mediathek:** die Bilder verschwinden aus PhotoRank, bleiben in der Mediathek aber unverändert
  liegen. Erst **Löschen in Fotos übernehmen …** gibt sie an die Fotos-App weiter.

Beides steht unter **Zuletzt gelöscht**, hinter Touch ID, mit **Wiederherstellen** samt
Bewertung und Ordner. Ein mit **L** gesperrtes Bild nimmt kein Löschbefehl mit; nur in der
Übersicht der Duplikate hebt ein eigener Knopf die Sperre auf.

### Bearbeiten

**⌘E** öffnet die Auswahl im Bearbeitungsprogramm, **Bild → Bearbeiten in** listet alle Programme,
die das Format öffnen können. Was dort gesichert wird, übernimmt PhotoRank von selbst: in einer
Mediathek als Bearbeitung, die auch die Fotos-App zeigt, in einem Ordner ersetzt es die Datei und
sichert vorher das Original. **Bild → Zurück zum Original …** stellt es wieder her. Speichert ein
Programm an einem anderen Ort, holt **Bild → Bearbeitung übernehmen** (⇧⌘E) das Ergebnis.

### Stapel: Panorama und Timelapse

Mehrere Bilder auswählen, Rechtsklick, **Als Panorama gruppieren** oder **Als Timelapse
gruppieren …**: aus der Reihe wird eine Kachel. Ein Doppelklick zeigt das Deckbild, der Rechtsklick
öffnet den Stapel mit allen Bildern. Eine Timelapse bekommt einen eigenen Ordner und lässt sich als
nummerierte Bildsequenz exportieren. Ein Panorama rechnet PhotoRank nicht selbst, es übergibt die
Reihe an die App PanoStitch, wenn sie installiert ist.

### Exportieren, Teilen, Duplikate

- **Ablage → Bilder exportieren …** (⌥⌘E) schreibt die Auswahl als JPEG, HEIC, TIFF, PNG oder als
  unverändertes Original an einen Ort deiner Wahl, mit Qualität, Kantenlänge und einem Schalter
  für die Metadaten.

  <img src="bilder/export.png" width="480" alt="Der Export-Dialog mit Format, Qualität, Kantenlänge und dem Schalter für EXIF und Ort">

- **Bild → Bilder teilen …** (⇧⌘S) reicht die Auswahl an die Freigabe von macOS weiter.
- **Bewerten → Bewertungen exportieren** schreibt Sterne und Markierungen als JSON oder CSV, oder
  die Originale der Auswahl mit XMP-Dateien für Lightroom und andere Programme. Zurück geht es
  über **Bewertungen importieren**.
- **Mediathek → Duplikate suchen** vergleicht Inhalte und zeigt Paare, die sicheren zuerst.
  Vorausgewählt ist nur, was sich ohne Verlust entfernen lässt, und entfernt wird erst nach einer
  Rückfrage. Bewertung und Ordner eines entfernten Duplikats gehen auf das Original über.

## Tastenkürzel

| Taste | Wirkung |
|---|---|
| **0–5** | Sterne für die Auswahl |
| **P** / **X** / **U** | Pick, Reject, Markierung zurücknehmen |
| **L** | Löschen sperren und entsperren |
| ⌫ / ⌘⌫ | löschen mit und ohne Rückfrage |
| Leertaste, Doppelklick | Lupe öffnen und schließen |
| ←/→/↑/↓, mit ⇧ | Auswahl bewegen und erweitern |
| ⌘0 / ⌘1 | in der Lupe: einpassen, Originalgröße |
| ⌘Z / ⇧⌘Z | widerrufen, wiederholen |
| ⇧⌘O | Quelle öffnen |
| ⇧⌘N / ⇧⌘A | neuer Ordner, Auswahl in den gewählten Ordner verschieben |
| ⌘E | im Bearbeitungsprogramm öffnen |
| ⇧⌘I / ⌥⌘E / ⇧⌘S | Medien importieren, Bilder exportieren, Bilder teilen |
| ⇧⌘R / ⌥⌘R | in Fotos zeigen, im Finder zeigen |
| ⌘R | Quelle neu laden |

## Was mit deinen Bildern passiert

- **Kein eigenes Archiv.** PhotoRank kopiert deine Bilder nirgendwohin. Die Quelle ist die
  Mediathek oder der Ordner selbst.
- **PhotoRanks eigene Daten liegen in einem Zusatzordner der Quelle:** `PhotoRank/` in einer Mediathek,
  `.photorank/` in einem Ordner. Dort liegen Bewertungen, Ordnerbaum, Stapel und der Papierkorb.
  Die Datenbank der Fotos-App fasst PhotoRank nie an, es geht immer über die Schnittstelle von
  Apple.
- **Bilddateien ändern sich nur auf deinen Befehl:** beim Import, beim Löschen in den Papierkorb,
  beim Zurückschreiben einer Bearbeitung oder eines Panoramas und beim Leeren der Karte.
- **In eine Mediathek schreibt PhotoRank nur bei beendeter Fotos-App.** Läuft sie, schreibt
  PhotoRank nicht und sagt, warum.
- **Sicherungen** der Bewertungen liegen zusätzlich auf dem Mac. Unter **Mediathek → Bewertungen
  wiederherstellen …** kommen sie zurück, falls der Zusatzordner verloren geht.
- **iCloud synchronisiert die Bewertungen nicht.** Sie liegen in der Quelle auf diesem Mac. Auf
  einen anderen Rechner kommen sie mit der Quelle selbst oder über den Export der Bewertungen.

Dieselbe Erklärung steht in der App unter **Hilfe → Wo PhotoRank speichert …**.

## Wenn etwas hakt

- **Die App lässt sich nicht öffnen:** siehe [„Dennoch öffnen“](#beim-ersten-start-dennoch-öffnen).
- **Die Mediathek ist leer oder es steht „Dateimodus“ da:** der Fotos-Zugriff fehlt. Unter
  **Systemeinstellungen → Datenschutz & Sicherheit → Fotos** für PhotoRank den vollen Zugriff
  einschalten und die App neu starten. Bleibt es dabei, die Freigabe zurücksetzen und beim
  nächsten Start neu beantworten:

  ```bash
  tccutil reset Photos de.oliver.dietzel.photorank
  ```

- **PhotoRank schreibt nicht in die Mediathek:** die Fotos-App beenden.
- **Für eine Fehlermeldung an den Entwickler:** **Hilfe → Fehlerdiagnose …** (⇧⌘D) sammelt
  Umgebung, Meldungen und Protokoll in einem Bericht zum Kopieren. Verschickt wird von selbst
  nichts.

