# Medikamentenlager auf GitHub Pages

Die Seite `index.html` ist nur zum Nachschauen (Suche, Draufsicht, Regalfront).
Die Daten liegen verschlüsselt in der Datei `data.enc.json`. Ohne Passwort sind sie nicht lesbar.

## Einmal einrichten

1. Bei GitHub ein neues Repository anlegen (z. B. `medikamentenlager`), öffentlich.
2. „Add file" → „Upload files": `index.html` hochladen, „Commit changes".
3. „Settings" → „Pages": Quelle „Deploy from a branch", Branch `main`, Ordner `/ (root)`, speichern.
4. In der Claude-App (Bearbeiten-Version) unten „Für das Team veröffentlichen" aufklappen.
5. Ein Passwort wählen (mindestens 12 Zeichen, am besten eine kurze Wortfolge), „Verschlüsselten Text erzeugen", dann „Kopieren".
6. In GitHub: „Add file" → „Create new file", Name `data.enc.json`, den Text einfügen, „Commit changes".
7. Nach ca. 1 Minute ist die Seite erreichbar unter `https://DEIN-NAME.github.io/medikamentenlager/`.
8. Link und Passwort ans Team geben, am besten in getrennten Nachrichten.

## Daten aktualisieren

1. In der Claude-App Einträge pflegen.
2. „Für das Team veröffentlichen": Text erzeugen, kopieren (gleiches Passwort wie bisher).
3. In GitHub `data.enc.json` öffnen, Stift-Symbol, den ganzen Inhalt ersetzen, „Commit changes".
4. Die Seite zeigt unten das Datum des letzten Stands.

## Gut zu wissen

- Die Seite und die verschlüsselte Datei sind öffentlich abrufbar. Der Schutz hängt am Passwort: Je länger und ungewöhnlicher, desto sicherer.
- Wird das Passwort geändert, muss `data.enc.json` neu erzeugt und hochgeladen werden.
- „Auf diesem Gerät merken" speichert das Passwort im Browser. Auf gemeinsam genutzten Geräten besser nicht ankreuzen.
- Die Seite enthält keine Patientendaten, nur Medikamentennamen und Standorte.
