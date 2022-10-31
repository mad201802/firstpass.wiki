## Nachrichtentyp Backend --> Frontend
```json
{
    "status": 1,
    "message": "Some message"
    "data": {},
    "errors": []
}
```

## Nachrichtentyp Frontend --> Backend
```json
{
    "type": "message_type UNLOCK",
    "data": {}
}
```

## Statuscodes

* **1**: OK/SUCCESS
* **2**: WRONG_MASTER_PASSWORD
* **3**: ACTION_NOT_ALLOWED
* **4**: UNKNOWN_ERROR