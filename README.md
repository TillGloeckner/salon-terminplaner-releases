# Salon-Terminplaner – Installation

Terminkalender, Kund:innenkartei und Leistungskatalog für Friseursalons.
Alle Daten bleiben lokal auf dem Mac, es gibt kein Konto und keinen Server.

**[⬇ Neueste Version herunterladen](https://github.com/TillGloeckner/salon-terminplaner-releases/releases/latest)**

---

## macOS

**Voraussetzung:** macOS 11 (Big Sur) oder neuer. Die App läuft auf Macs mit Apple-Chip (M1, M2 …) und mit Intel-Prozessor.

### 1. Herunterladen

1. Den Link [Neueste Version](https://github.com/TillGloeckner/salon-terminplaner-releases/releases/latest) öffnen.
2. Unter **Assets** die Datei **`Salon-Terminplaner_…_universal.dmg`** anklicken.
   Die anderen Dateien (`.exe`, `.tar.gz`, `.sig`, `latest.json`) werden nicht gebraucht.

### 2. Installieren

1. Die heruntergeladene `.dmg`-Datei im Ordner **Downloads** doppelklicken.
2. Im Fenster, das sich öffnet, das Symbol **Salon-Terminplaner** auf den Ordner **Programme** ziehen.
3. Das Fenster schließen und im Finder links neben „Salon-Terminplaner“ auf das Auswerfen-Symbol ⏏ klicken.

### 3. Beim ersten Start freigeben (einmalig)

Die App ist nicht über das kostenpflichtige Apple-Entwicklerprogramm signiert.
macOS blockiert sie deshalb beim ersten Öffnen und meldet zum Beispiel
*„Diese Software muss aktualisiert werden“* oder *„Apple konnte nicht überprüfen …“*.
Das ist einmal pro Mac zu erledigen:

1. **Terminal** öffnen: <kbd>⌘</kbd> + <kbd>Leertaste</kbd> drücken, `Terminal` eintippen, <kbd>Enter</kbd>.
2. Diese Zeile hineinkopieren und <kbd>Enter</kbd> drücken:
   ```sh
   xattr -dr com.apple.quarantine /Applications/Salon-Terminplaner.app
   ```
   Es erscheint keine Rückmeldung – das ist richtig so. Terminal kann geschlossen werden.
3. Den Salon-Terminplaner über **Programme** oder das Launchpad starten.

> **Alternativ ohne Terminal** (je nach macOS-Version verfügbar): App einmal öffnen, die Meldung schließen, dann
> **Systemeinstellungen → Datenschutz & Sicherheit** ganz nach unten scrollen und bei „Salon-Terminplaner wurde blockiert“ auf **Dennoch öffnen** klicken.

### 4. Erste Schritte

- Unter **Einstellungen** Salonname, Logo und Öffnungszeiten eintragen.
- Unter **Mitarbeiter:innen** und **Leistungen** das Team und den Leistungskatalog anlegen.
- Zum Ausprobieren gibt es in einer leeren Datenbank **Einstellungen → Demo-Daten laden**.

---

## Updates

Beim Start prüft die App, ob es eine neue Version gibt, und zeigt dann oben einen Hinweis.
Mit **Ansehen → Jetzt installieren und neu starten** wird das Update eingespielt.

- Installiert wird nur, wenn du zustimmst – nie mitten in der Arbeit.
- Vorher legt die App automatisch eine Sicherung aller Daten an.
- Der Freigabe-Schritt aus Abschnitt 3 ist bei Updates **nicht** nötig.
- Von Hand suchen: **Einstellungen → Programm-Updates → Nach Updates suchen**.

---

## Daten und Sicherung

Die Daten liegen nur auf diesem Mac, unabhängig von der installierten App (Pfad unter **Einstellungen → Daten und Sicherung**).

- **Automatisch:** An jedem Tag, an dem die App gestartet wird, entsteht eine Sicherung; die letzten 14 bleiben erhalten.
- **Bitte regelmäßig zusätzlich:** **Einstellungen → Sicherung exportieren** auf einen USB-Stick oder ein anderes Laufwerk.
  Nur das schützt vor Geräteausfall, Diebstahl oder Wasserschaden.
- **Umzug auf einen neuen Mac:** dort die App installieren und **Einstellungen → Sicherung einlesen** wählen.

**Datenschutz:** Die Kund:innenkartei kann Gesundheitsangaben (Allergien) enthalten. Bitte unter
**Systemeinstellungen → Datenschutz & Sicherheit → FileVault** die Verschlüsselung einschalten und den Mac mit einem Passwort schützen.

---

## Windows

Windows 10 oder 11: Unter [Neueste Version](https://github.com/TillGloeckner/salon-terminplaner-releases/releases/latest) die Datei
**`Salon-Terminplaner_…_x64-setup.exe`** herunterladen und ausführen. Erscheint „Der Computer wurde durch Windows geschützt“,
auf **Weitere Informationen → Trotzdem ausführen** klicken.

---

## Deinstallieren

Die App aus **Programme** in den Papierkorb ziehen. Die Daten bleiben dabei erhalten.
Sollen auch sie gelöscht werden: im Finder <kbd>⌘</kbd> + <kbd>⇧</kbd> + <kbd>G</kbd>, `~/Library/Application Support/de.salon.terminplaner` eingeben
und den Ordner löschen – **vorher eine Sicherung exportieren**, falls die Daten noch gebraucht werden.

## Bei Problemen

Bitte den Entwickler kontaktieren und, wenn möglich, die Protokolldatei mitschicken:
im Finder <kbd>⌘</kbd> + <kbd>⇧</kbd> + <kbd>G</kbd> und `~/Library/Logs/de.salon.terminplaner` eingeben.
