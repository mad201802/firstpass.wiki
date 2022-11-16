## Commands
- get list of recent database (LIST_DBS)
- create database (`CREATE_DB`)
- open database - gibt infos (z.B. braucht noch 2fa), kategorien und passwörter zurück (`OPEN_DB`)
  - ansonsten load category (`LOAD_CAT`)
- load password - lädt das passwort selber um es anzuzeigen (`LOAD_PW`)
- create category (`CREATE_CAT`)
- create password (`CREATE_PW`)
- check password strength (`PW_STRENGTH`)
- close database (`CLOSE_DB`)
- shutdown backend (`SHUTDOWN`)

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
```json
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

```json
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