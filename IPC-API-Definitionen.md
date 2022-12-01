## Commands
- (LIST_DBS) Liste der letzten Datenbanken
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
- (CREATE_DB) Erstellt eine neue Datenbank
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
- (OPEN_DB) Öffnet eine bestehende Datenbank
```
Request:
{
    filepath: "C:\\Users\\Alex\\Desktop\\passwords.fpdb",
    masterpassword: "My$ecretMasterpassword"
}

Response: **_Gleiche wie CREATE_DB_**
```
- (CREATE_ENTRY) Erstellt einen neuen Eintrag (Nutzername, Password, URL, Notizen, etc.)
- (CREATE_CATEGORY) Erstellt eine neue Kategorie
- (GET_PASSWORD) Lädt ein Passwort von einer bestimmten Eintrag
- (CHECK_STREGTH) Checkt die Passwortstärke
- (CLOSE_DB) Schließt eine Datenbank
- (SHUTDOWN) Fährt das Backend herunter

## Asynchronous requests
What happens when the frontend ask for a category, then a pasword strength check?
- Frontend sends LOAD_CAT, backend begins loading the category from DB.
- Frontend sends PW_STRENGTH, backend still busy loading category.
- Backend finishes LOAD_CAT & sends data to frontend.
- Frontend is waiting for an answer for LOAD_CAT & PW_STRENGTH, resolves both with answer for LOAD_CAT
- backend finishes checking password, but answer is ignored by the frontend.

Solution: add an _id to every call so asynchronous calling is possible? \
To improve performance, make backend asynchronous, so it can actually load a category and check the strength simultaneosly?

## Response Structure
Example for `OPEN_DB` response
```js
{
  "error": null,
  "categories": [
    {
      "name": "Socials",
      "passwords": [
        {
          "name": "Twitter",
          "url": "https://twitter.com/",
          "note": "Login für twitter",
          "password": "uii_wild",
          "email": "",
          "username": "userXYZ"
        },
        {
          "name": "Instagram Account 1",
          "url": "https://instagram.com/",
          "note": "Instagram Login für meinen ersten Account",
          "password": "sheeeeeeesh",
          "email": "mymail@sheesh.com",
          "username": "account1"
        }
      ]
    },
    {
      "name": "Uni",
      "passwords": [
        {
          "name": "Gitlab",
          "url": "https://gitlab.mi.hdm-stuttgart.de",
          "note": "",
          "password": "password1234",
          "email": "",
          "username": "tom"
        }
      ]
    }
  ]
}

{
  "error": {
    "code": 32,
    "message": "Database Connection failed, file not found.",
  }
}
```


## Request Structure

```js
{
  "type": "OPEN_DB",
  "path": "C:/Users/tom/Firstpass/default.kpdb",
  "password": "mypassword"
}

// create a new password
{
  "type": "CREATE_PW",
  "category": "Social",
  "name": "Twitter",
  "url": "https://twitter.com/",
  "note": "twitter sheeesh",
  "username": "user123",
  "email": "",
  "password": "test1234"
}

// Shut down backend, close connections gracefully
{
  "type": "SHUTDOWN",
}
```