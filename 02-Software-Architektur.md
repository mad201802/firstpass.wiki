# Benötigte Teilkomponenten

## Hauptstruktur

* Frontend (Electron + JS) -> Direkte Verarbeitung von JSON in JS
* Schnittstelle Frontend <-> Backend: JSON Messages über IPC, stdin, stdout
* Backend (Java) -> JSON Mapper auf der Java Seite
* Schnittstelle Backend <-> DB: JDBC SQLite
* Datenbank (Lokale Single File Datenbank)

## Backend (Details)

* Datenbank-Controller (JDBC)
* Authentication (LogIn, LogOff, Sessions, ...)
* Encryption (Key-Management)
* JSON Parser
* API für Kommunikation mit Frontend (Frontend fragt Infos immer bei Backend an)
* Logik (Sicherheits-Check von Passwörtern, Passwort-Generator, Reminder für Passworterneuerung)
