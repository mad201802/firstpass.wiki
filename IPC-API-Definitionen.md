## Database
- [X] (CREATE_DB) Erstellt eine neue Datenbank
```
Request:
{
    filepath: "C:\\Users\\Alex\\Desktop\\passwords.fpdb",
    masterpassword: "My$ecretMasterpassword"
}

Response:
{
    categories: [
        {
            id: 0,
            name: "Uncategorized"
        },
        ...
    ],
    entries: [
        {
            id: 0,
            name: "Netflix",
            username: "max@mustermann.de"
            password: 16 // Anzahl der Buchstaben??
        },
        ....
    ]
}
```
- [X] (OPEN_DB) Öffnet eine bestehende Datenbank
```
Request:
{
    filepath: "C:\\Users\\Alex\\Desktop\\passwords.fpdb",
    masterpassword: "My$ecretMasterpassword"
}

Response: [Gleiche wie CREATE_DB]
```

- [X] (LIST_RECENT_DBS) Liste der letzten Datenbanken 
```
Request: None

Response:
{
    databases: [
        "C:\\Users\\Alex\\Desktop\\passwords.fpdb",
        "C:\\Users\\Momo\\Documents\\passwords.fpdb"
    ]
}
```
- [X] (CREATE_ENTRY) Erstellt einen neuen Eintrag (Nutzername, Password, URL, Notizen, etc.)
```
Request:
{
    name: "Google Mail",
    username: "max@mustermann.de",
    password: "dkq)=F"§NU§)",
    category_id: 1,
    url: "https://google.com/",
    notes: "Das ist ein kleiner Notiz"
}

Response:
{
    id: 0,
    name: "Google Mail",
    username: "max@mustermann.de"
    password: 16 // Anzahl der Buchstaben??
}
```
- [X] (UPDATE_ENTRY) Aktualisiert einen Eintrag (Nutzername, Password, URL, Notizen, etc.)
```
Request:
{
    id: 0,
    password: "EinNeuesPassword",
    notes: "Das ist ein neuer Notiz"
}

Response:
{
    
    name: "Google Mail",
    username: "max@mustermann.de"
    password: 22 // Anzahl der Buchstaben??,
    notes: "Das ist ein neuer Notiz"
}
```
- [X] (CREATE_CATEGORY) Erstellt eine neue Kategorie
```
Request:
{
    name: "Online Games"
}

Response:
{
    id: 5,
    name: "Online Games"
}
```
- [X] (GET_PASSWORD) Lädt ein Passwort von einer bestimmten Eintrag
```
Request:
{
    entry_id: 5
}

Response:
"Plain Text Password"
```
- [x] (GET_ENTROPY) Erfragt die Passwort-Entropy beim Backend
```
Request:
{ 
    "data": { 
        "passwordToCompute": "password"
         }
}

Response:
{
    entropy: 82.53716
}
```
- [X] (CLOSE_DB) Schließt eine Datenbank
```
Request: None

Response:
OK

```