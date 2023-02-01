# Einleitung

# Frontend (Electron, Javascript)

# Backend (Java)
In Firstpass ist das Backend das Funktionale Stück der Anwendung. Wenn eine Anfrage vom Frontend gesendet wird, wird diese Verarbeitet und eine Antwort zurückgeschickt. Der Datenbankzugriff, die Geschäftslogik und die Verschlüsselung passiert alles hier.

![general_architecture](https://user-images.githubusercontent.com/45396189/215898391-b61a9dd4-775d-4c9a-80c0-9d77fd07fed6.png)
Abbildung 1: Generelle Architektur des Backend

Wenn das Backend mit dem Frontend zusammen gestartet wird, wird der IPC Handler initialisiert. Dieser ist dafür zuständig, die Nachrichten über den IPC Stream zu empfangen (im richtigen Encoding) und Nachrichten zu senden. Wenn nun ein Request vom Frontend im Backend eintrifft, wird die Nachricht in ein String Objekt gepackt, das an den Message Parser weitergeleitet wird. Der Aufbau der Nachricht ist unter dem Punk **...** zu finden. Zuerst wird der Nachrichten Typ extrahiert. Nachrichtentypen, sowie die Daten des Request und Response und das Callback können mit einer Funktion hinzugefügt werden. Wurde der Nachrichtentyp in den registrierten Callbacks gefunden, wird nun die JSON vollständig geparsed und die Requestdaten an das Callback weitergeleitet. Im Callback findet der Datenbankzugriff, die Geschäftslogik sowie die Verschlüsselung statt. Das Callback erwartet als Returnwert den Responsetyp, der bei der Registrierung definiert wurde. Das Responseobjekt wird nun in eine JSON geparsed und an das Frontend geschickt. Sollte innerhalb des Callbacks etwas schiefgehen, werden Errors automatisch von der Message Parser Klasse gefangen und eine Errornachricht an das Frontend geschickt.

Im folgenden werden alle Klassen, deren Aufgabe und Zusammenhang erläutert: 

## Config
@LeoTLM
### Schemas

## Database
### Drivers

### Models

## Encryption
### Exceptions
### Symmetric

## IPC
### Communication
### Exceptions
### Handler
### Interfaces
### Models
### Parser

## Logic
### Strength Analyzer

## Manager
### PasswordManager

## Utils
### CLI
### Utils