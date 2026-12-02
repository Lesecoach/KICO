# KIKO – Lese-Helfer zur Kohärenzbildung (Klasse 3/4)

KIKO begleitet ein Kind durch den Text „Spuren im Schnee“ (7 Schritte) und als Transfer durch „Barry“ oder „Die Honigbiene“.

- Links steht der Text dauerhaft mit Zeilennummern (alle 5 Zeilen). Kinder können Wörter antippen und KIKO fragen oder sie farbig markieren.
- Rechts läuft das Gespräch. Claude führt das Gespräch nach dem Systemprompt der Projektgruppe.
- Bilder werden live erzeugt, wahlweise mit Google Gemini oder OpenAI. Das Referenzbild `bilder/referenz_lotte_bruno.jpg` wird jedes Mal mitgeschickt, damit Lotte und Bruno gleich aussehen.

## Adresse

https://lesecoach.github.io/KICO/ (sobald GitHub Pages aktiviert ist; Groß-/Kleinschreibung beachten, `KICO` groß)

QR-Code: `qr-kiko.png`

## Einrichten

1. GitHub: Settings → Pages → „Deploy from a branch“ → Branch `main`, Ordner `/ (root)` → Save.
2. App öffnen → oben rechts „Lehrkraft“:
   - Anthropic-API-Schlüssel (console.anthropic.com)
   - Bilddienst wählen und Schlüssel eintragen: Gemini (aistudio.google.com) oder OpenAI (platform.openai.com)
   - „Claude testen“ und „Bild testen“ antippen
   - Optional eine Geheimzahl für den Lehrkraftbereich festlegen
3. Die Einstellungen gelten nur für diesen Browser auf diesem Gerät. Auf jedem iPad einmal eintragen.

## Wichtig

- Prototyp ohne Server: Die Schlüssel liegen im Browser des Geräts. Wer das Gerät in der Hand hat, kann sie mit etwas Technikwissen auslesen. Für den Schuleinsatz sollten die Schlüssel auf einen kleinen Server umziehen.
- Gespräche, Markierungen und Bilder werden nur auf dem Gerät gespeichert („Neu beginnen“ löscht sie).
- Kosten fallen pro Gespräch (Claude) und pro Bild (Gemini/OpenAI) auf den jeweiligen Konten an.

## Dateien

- `index.html` – Oberfläche, Systemprompt und technischer Anhang für KIKO
- `app.js` – Texte, Ablauf, Claude- und Bildanbindung
- `bilder/referenz_lotte_bruno.jpg` – Referenzbild
