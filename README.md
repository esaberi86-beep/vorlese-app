# Vorleser

Eine einfache Vorlese-App im Browser: Text einfügen, Stimme wählen, zuhören. Der gerade gelesene Satz wird farbig markiert, so kannst du mitlesen.

## Funktionen

- **Dokumente öffnen** – PDF, Word (.docx), TXT, Markdown und HTML per Knopf „Datei öffnen“ oder einfach ins Fenster ziehen
- **Vorlesen** mit den Knöpfen Vorlesen, Pause, Fortsetzen und Stopp
- **Lesemodus** – der aktuelle Satz wird hervorgehoben und automatisch ins Bild gescrollt
- **Ab einem bestimmten Satz starten** – einfach im Lesemodus auf den Satz tippen
- **Stimme wählen** – deutsche Stimmen stehen oben, weitere Sprachen darunter
- **Englische Begriffe richtig aussprechen** – Wörter wie „Machine Learning“ oder „Supply Chain Management“ werden erkannt und mit einer englischen Stimme gelesen. Eigene Begriffe kannst du ergänzen
- **Tempo und Tonhöhe** einstellbar (0,5- bis 2-fach)
- **Fortschrittsanzeige** – „Satz 12 von 40“
- **Merkt sich alles** – Text, Stimme, Tempo und Tonhöhe bleiben nach dem Schließen erhalten
- **Saubere Satzerkennung** – Abkürzungen wie „z. B.“, „Dr.“ oder „3.“ werden nicht als Satzende behandelt
- **Hell- und Dunkelmodus** – automatisch nach der Einstellung deines Geräts

## Technik

- Eine einzige Datei: `index.html` (HTML, CSS und JavaScript, ohne Framework, ohne Server)
- Sprachausgabe über die **Web Speech API** (`speechSynthesis`), die in modernen Browsern eingebaut ist
- **Läuft komplett im Browser.** Es werden **keine Daten gesendet** – kein Server, kein Konto, keine Analyse, kein API-Schlüssel
- Text und Einstellungen liegen nur im Speicher deines Browsers (localStorage) auf deinem Gerät
- **Dokumente werden nur auf deinem Gerät gelesen** und nirgendwohin hochgeladen. Für PDF ([pdf.js](https://mozilla.github.io/pdf.js/)) und Word ([mammoth.js](https://github.com/mwilliamson/mammoth.js)) lädt die App beim ersten Öffnen eine Lesehilfe von cdnjs – dafür braucht es einmal Internet

## Benutzung

1. App öffnen (online über GitHub Pages oder `index.html` lokal im Browser)
2. Text in das Feld einfügen
3. Unten eine Stimme, das Tempo und die Tonhöhe wählen
4. **▶ Vorlesen** antippen

Statt Text einzufügen, kannst du auch ein Dokument öffnen. Eingescannte PDFs (nur Bilder, kein echter Text) und alte Word-Dateien (.doc) gehen nicht.

## Hinweis zu den Stimmen

Die Stimmen kommen **nicht aus der App, sondern von deinem Gerät und Browser**. Deshalb klingt die App überall etwas anders, und die Auswahl ist unterschiedlich groß.

Tipps für gute deutsche Stimmen:

- **Windows:** Microsoft **Edge** – sehr natürliche Online-Stimmen (z. B. „Katja“, „Conrad“)
- **iPhone, iPad und Mac:** **Safari** – zusätzliche, bessere Stimmen kannst du in den Systemeinstellungen unter *Bedienungshilfen → Gesprochene Inhalte → Stimmen* kostenlos laden
- **Android:** Chrome mit der Google-Sprachausgabe

Hinweis: Einige besonders natürliche Stimmen (z. B. in Edge oder Chrome) arbeiten online beim Anbieter des Browsers. Die App selbst sendet nichts.

## Auf dem Handy

- **Stummschalter aus und Lautstärke hoch** – auf dem iPhone bleibt die Sprachausgabe sonst stumm
- Die Sprachausgabe startet erst, **nachdem du einen Knopf angetippt hast** (Schutz der Browser vor automatischem Ton)
- Wenn der Bildschirm sich sperrt oder du die App wechselst, hört das Vorlesen meist auf – dann einfach „Fortsetzen“ antippen
