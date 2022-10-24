# Was ist Firstpass
Firstpass soll es den Nutzern erlauben, ihre Passwörter sicher und einfach abzulegen. Unter anderem bieten wir einen Passwortgenerator an, der automatisch sichere Passwörter generiert. Dieser ist nahtlos in den Manager eingebunden und kann nach belieben konfiguriert werden. Aber nicht nur Nutzername und ein Passwort können abgespeichert werden: Es ist zusätzlich möglich eine URL zu der Website mit abzuspeichern, um einfacher auf diese zu gelangen. Auch kann ein Notiz hinterlassen werden, der selbstverständlich mitverschlüsselt wird. Die Sicherheit der Daten haben bei uns höchste Priorität!

# Needs and Pains
* Nutzer speichern oft ihre Passwörter im Browser. Das ist höchst unsicher und kann von Angreifern ohne großen Aufwand abgegriffen werden
* Den Nutzern die Möglichkeit geben ihre Passwörter geordnet und sicher abzuspeichern.
* Eine ausgezeichnete User Experience anzubieten

# Anforderungsanalyse
## Fachliche Anforderungen
* Nur sichere Passwörter sollen als Master Passwort erstellt werden können
* Nur sichere Passwörter sollen von dem Passwortgenerator erstellt werden.
* Anmeldung mit einem Master Passwort
* Anmeldedaten (Username, Passwort, URL, Notizen, Erstelldatum) hinzufügen/löschen
* Passwort-Generator für sichere Passwörter (versch. Einstellungen z.B. min. Zeichenanzahl, Sonderzeichen)
* Sortieren/Gruppieren nach Eigenschaften (Service, Erstelldatum)
* Verschiedene Verschlüsselungsarten für das speichern der Passwörter in einer Datenbank
* Backup der gespeicherten Passwörter (Papierkorb)
* Anzeigen der Sicherheit der Passwörter bei Eingabe
* Benachrichtigung zum Ändern eines Passworts setzen können
* Text aus Bildern auslesen [Hier](https://www.geeksforgeeks.org/tesseract-ocr-with-java-with-examples/)
* 2FA [Hier](https://medium.com/@ihorsokolyk/two-factor-authentication-with-java-and-google-authenticator-9d7ea15ffee6)
* HaveIBeenPwned Integration (erste 5 Zeichen eines Passwort-Hashes werden auf Sicherheit geprüft)
_* Verschiedene Sprachen (DE, EN, etc.)_
* Standardlogos für Passworteinträge

## Technische Anforderungen
* Alle Datenbankeinträge sind verschlüsselt und werden nur beim Client entschlüsselt
* Die Kommunikation zwischen Frontend und Backend basiert auf einer IPC Pipe
* ~Validierung der Felder (E-Mail, etc.)~

## Funktionale Anforderungen
* AES256 für das speichern der Passwörter verwenden
* SQLite als Datenbankformat in Kombination mit JDBC

# MVP Requirements
* Erstellen einer Datenbank
* Erstellen eines Masterpassworts
* Auflistung aller Passwörter
* Ein Passwort hinzufügen (inkl. Nutzername und z.B. URL)
* Kopieren eines Passwortes in die Zwischenablage ohne dieses zu sehen
* Sicheres abspeichern der Datenbank

## Gruppeneinteilung
Name | Frontend | Backend
-------- | -------- | --------
Alexander Bossert | X | -
Antonia Herdtner | X | -
Leonard "Jean" Laise | - | X
Luca von Kannen | - | X
Maurice Dolibois | X | X
Michael Dick | X | X
Tom Flocken | X | -