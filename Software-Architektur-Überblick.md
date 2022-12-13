# Benötigte Teilkomponenten

## Hauptstruktur

* Frontend (Electron + JS) -> Direkte Verarbeitung von JSON in JS
* Schnittstelle Frontend <-> Backend: JSON Messages über IPC, stdin, stdout
* Backend (Java) -> JSON Mapper auf der Java Seite
* Schnittstelle Backend <-> DB: JDBC SQLite
* Datenbank (Lokale Single File Datenbank)

## Backend (Details)

* Datenbank-Controller (JDBC) [Nitrite](https://www.dizitart.org/nitrite-database.html)
* Authentication (LogIn, LogOff, Sessions, ...)
* Encryption (Key-Management)
* JSON Parser
* API für Kommunikation mit Frontend (Frontend fragt Infos immer bei Backend an)
* Logik (Sicherheits-Check von Passwörtern, Passwort-Generator, Reminder für Passworterneuerung)

## Teilkomponente
* Interface für die IPC Kommunikation
* Interface und Factory für Datenbankkommunikation (späteres austauschen gegen voll-verschlüsseltes XML File)
* Interface und Factory für den Verschlüsselungsalgorithmus


## Frontend (Details)

* Electron Desktopanwendung (Startet den Java Prozess im Hintergrund)
* Grundlogik für Navigation durch die Seiten und Menüs
* Kommunikationsschnittstelle mit Java

## Datenbank (Details)

* Single-File-Datenbank wie SQLite
* Verschlüsselte Datenbank-Datei
* Speicherort entweder in Programmfolder oder an benutzerdefiniertem Ort