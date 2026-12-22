# Weltküche – Der Küchen-Reisepass

Gerichte und Drinks aus aller Welt als installierbare Web-App: https://adrianj290306.github.io/Weltkueche/

## Neue Gerichte ergänzen

[`neue-gerichte.txt`](neue-gerichte.txt) bearbeiten, eine Zeile pro Gericht anhängen, committen:

    Land | Gericht | Kurzbeschreibung | Minuten

Mehr (Getränke, neue Länder) steht oben in der Datei. Die App holt sich neue Gerichte selbst, eine Neuinstallation ist nicht nötig.

## Dateien

- `neue-gerichte.txt` – alles, was dazukommt. Häkchen hängen am Namen.
- `gerichte.json` – Grundbestand. Häkchen hängen an der Position: Texte ändern ist ok, Zeilen einfügen, löschen oder umsortieren nicht.
- `index.html` – die App, `sw.js` – Offline-Betrieb (Netz zuerst). Kein Build nötig.

## Fortschritt

Häkchen, Merkliste, Tagebuch, Vorrat und eigene Gerichte liegen im Browser (localStorage). Umzug auf ein anderes Gerät: „Mein Pass“ → „Sicherung speichern“ / „Sicherung laden“.

Schriften: Archivo, Fraunces und Space Mono (SIL Open Font License).
