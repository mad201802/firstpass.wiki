# Was ist FirstPass?
Firstpass soll es den Nutzern erlauben, ihre Passwörter sicher und einfach abzulegen. Unter anderem bieten wir einen Passwortgenerator an, der automatisch sichere Passwörter generiert. Dieser ist nahtlos in den Manager eingebunden und kann nach belieben konfiguriert werden. Aber nicht nur Nutzername und ein Passwort können abgespeichert werden: Es ist zusätzlich möglich eine URL zu der Website mit abzuspeichern, um einfacher auf diese zu gelangen. Auch kann ein Notiz hinterlassen werden, der selbstverständlich mitverschlüsselt wird. Die Sicherheit der Daten haben bei uns höchste Priorität!

## Login / Erstellen einer Datenbank
_Wie kann man sich einloggen? Wie erstelle ich eine neue Datenbank? Wie funktioniert das alles?_

Nach dem Start des Programms hat der Nutzer die Möglichkeit, eine bestehende Datenbank zu laden oder eine neue zu erstellen.

![grafik](https://user-images.githubusercontent.com/44781682/213874143-dc46d734-c9e1-40d2-b999-7a80bbb453a6.png)

### Datenbank Laden

Firstpass merkt sich über eine auf dem System gespeicherte Config-Datei im `.json` Format, welche Datenbanken zuletzt geöffnet wurden. Diese werden bei einem Klick ins Textfeld `Select a database...` in einem Drop-Down Menü aufgelistet, um dem Nutzer ein unnötiges Durchklicken seines Dateisystems zu ersparen.
Man kann entweder eine der vorgeschlagenen Datenbanken wählen, oder über einen Klick auf die `Open File...`-Option einen Datei-Manager öffnen und eine `.fpdb`-Datei wählen.

Nun muss nur noch das Masterpasswort in das 2. Textfeld eingegeben werden und die Datenbank kann mit einem Klick auf "Login" geöffnet werden. 


### Neue Datenbank erstellen

Um eine neue Firstpass-Datenbank zu erstellen, muss der Nutzer nur auf die `+`-Schaltfläche klicken.
Die Ansicht wechselt zu: 

![grafik](https://user-images.githubusercontent.com/44781682/213874527-d90c4b79-0d4d-467c-a37a-620f6e5d164b.png)

_Füllt man die Felder aus, passt sich der Dateiname sofort automatisch dem eingegeben Vault-Namen an. Gibt man das Masterpasswort ein, indiziert einem der farbige Balken unten den Textfeldern die Stärke des vergebenen Passworts. Der grüne ✔ wird zu einem roten ❌, wenn die Passwörter nicht übereinstimmen oder kein Passwort eingetragen wurde._

![grafik](https://user-images.githubusercontent.com/44781682/213874507-d401bbc8-b9cf-499e-9163-75c87bb7c4ae.png)

Über den Button `Create` wird die Datenbank dann mit den angegeben Merkmalen erstellt. 


## Passwörter
_Wo sehe ich meine Passwörter? Welche Informationen kann ich abspeichern?_

### Ansehen

Mit einem Klick auf den gewünschten Eintrag gelangt man zu einer Detail-Übersicht des Eintrags.
<br> Über das Icon 
![grafik](https://user-images.githubusercontent.com/44781682/213877256-eeb3d844-a62a-46ee-8e42-1231aa2096e5.png)
 kann man die Werte direkt in die Zwischenablage kopieren.


### Abspeichern

Um einen neuen Passwort-Eintrag anzulegen, einfach auf den `+ New`-Button klicken.
 
![grafik](https://user-images.githubusercontent.com/44781682/213875340-a7d891cb-ff71-402d-a511-57bcab9b9e83.png)

| Feld | Beschreibung |
|------|--------------|
| `Name` | Der Name des neuen Eintrags. |
| `URL` | Die URL der Website, auf der das Passwort verwendet wird. <br> _Das Icon des Eintrags wird sich automatisch an das der angegebenen Seite anpassen._ |
| `Username` | Der Username des Accounts. |
| `Password` | Das Passwort des Accounts.  |


> ![badge-info][badge-info]<br>
> Die Leiste unter dem Passwort-Feld gibt die Stärke des Passworts an, um dich vor zu schwachen Passwörten zu warnen.

### Ändern

Wählt man einen Eintrag, können alle Felder des Eintrags angepasst werden. 
Ein Feld wird editierbar, wenn man auf das ✏️-Symbol klickt. 
<br> Um die vorgenommenen Änderungen zu übernehmen, einfach auf `✔ Apply` klicken.

### Löschen

Unten in der Mitte befindet sich ein `Delete`-Button. Über diesen kann der Eintrag entfernt werden.

### Kategorien

Standardmäßig gibt es nur die Rubrik `Ungetegorized` in der Seitenleiste zur Auswahl. 

Um eine neue Kategorie zu erstellen, einfach auf die Schaltfläche `+` oben links klicken, einen Namen für die neue Kategorie eingeben und anschließend mit `Add` bestätigen. <br>
Passwörter können per Drag and Drop in andere Kategorien verschoben werden. 

Kategorien können über die Icons ✏️ und 🗑️ umbenannt bzw. gelöscht werden. 

## Einstellungen
_Wo finde ich die Einstellungen? Was kann ich alles einstellen?_

## Passwortgenerator
_Was sind sichere Passwörter? Wie kann man diese generieren_

# Git-Workflow
Unser Workflow ist sehr ähnlich, wenn nicht sogar identisch zu Git-Flow:
Im Mittelpunkt steht der sogenannte „develop“ Branch, der den aktuellen Stand der Entwicklung abbildet. Neben dem „develop“ Branch ist auch der „main“ Branch von zentraler Bedeutung, dieser repräsentiert fertige Produktversionen.
Diese beiden Branches sind die einzigen, die beständig sind - also nicht wieder gelöscht werden, nachdem sie ihren Zweck erfüllt haben.
Kleine Features können direkt am „develop“ Branch entwickelt werden, während größere Features in eigenen Feature Branches auszulagern sind. Beim Zurückführen eines Feature Branches in den „develop“ Branch ist darauf zu achten, dass dieser Branch in der Historie sichtbar bleibt. Aus dem Grund sollte hier kein „rebase“ verwendet werden und bei einem „merge“ sollte die Option „--no-ff“ („No fast forward“) verwendet werden.
Soll ein Release vorbereitet werden, so wird aus dem „develop“ Branch heraus ein „release“ Branch erstellt, wobei dieser Branch immer noch einen Suffix mit der Versionsnummer im Namen erhält (z. B. „release-1.2“). Auf diesem Branch sollten nur noch Bugfixes vorgenommen werden. Ist die Version bereit zur Veröffentlichung, so wird der „release“ Branch auf den „main“ Branch geführt und dort getaggt
# Installation und Verwendung
_Wie kann man das Programm installieren/verwenden? Gibt es eine .jar, etc.?_
# Dokumentation
_Wo ist die Dokumentation zu finden? (wahrscheinlich separate Wiki Page)_
# Technologien
_Welche Technologien wurden verwendet? (Link zu der Wiki Page)_
# Anmerkungen in Bezug auf den Bewertungsbogen
## Kategorien
_Welche Kategorien haben wir uns ausgesucht?_
## Anforderungsanalyse
_Link zur Anforderungsanalyse_
## Testing
_Wie wird unsere Applikation getestet? Wo befinden sich die Tests? Unit Tests? E2E Testing? Integration Tests?_
## Schnittstellen
_???_
## Softwarearchitektur
_Link zur Doku_

- [Die Software-Architektur von Firstpass](https://github.com/mad201802/firstpass/wiki/Architektur)

# Known Issues
_???_
# Reflexion
_Was lief gut? Was lief schlecht?_

# Authors
[@Maurice Dolibois](https://github.com/mauricedolibois)
[@Antonia Herdtner](https://github.com/antooniia)
[@Alexander Bossert](https://github.com/Alex220701)
[@Michael Dick](https://github.com/mad201802)
[@Leonard Laisé](https://github.com/LeoLTM)
[@Tom Flocken](https://github.com/nlfmt)
[@Luca von Kannen](https://github.com/lv042)



<!-- JUST FOR VISUALS -->
[badge-info]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/info.svg 'Info'
[badge-issue]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/issue.svg 'Issue'
[badge-check]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/check.svg 'Check'
[badge-warning]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/warning.svg 'Warning'
[badge-error]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/error.svg 'Error'