# Eine App, zwei Zugänge

- Team-Passwort: Schatzsuche zum Nachschauen.
- Admin-Passwort: öffnet nach dem Login den Schatz-Creator zum Bearbeiten.

## Einmal einrichten
1. Im Repository `index.html` und `creator.html` hochladen (bestehende `index.html` ersetzen).
2. GitHub-Zugangsschlüssel (Token) anlegen: Profilbild → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
3. Nur dein Medikamentenlager-Repository auswählen, bei „Contents" Read and write. Token kopieren.
4. `.../creator.html` öffnen, Karte „GitHub-Verbindung": Repository, Token und Team-Passwort eintragen, „Verbinden".
5. Darunter „Admin-Passwort festlegen" (mindestens 12 Zeichen, anders als das Team-Passwort).

## Danach
1. Auf jedem Gerät die Schatzsuche öffnen und das Admin-Passwort eingeben. Der Schatz-Creator öffnet sich.
2. Änderungen werden nach wenigen Sekunden selbst gespeichert.
3. „Abmelden" in der Karte „GitHub-Verbindung" entfernt den Zugang vom Gerät.
