The API is a HTTP REST API. It only serves json results with the `Content-Type: application/json`.
As a standard REST API, it uses HTTP verbs to separate actions. (GET, POST, PUT, DELETE)

By default, the API is listening on port `8080`.

Every responses must use the following template :
```
{
	"status": "success",       // only "success" or "error"
	"code": 0,                 // see the "code list" below
	"message": "Some message", // required only in ERROR code. Not mandatory on success
	"data" : {}                // any kind of json type : object, array, string, number, ... If error, no data are returned.
}
```

All the JSON fields are **lowercase** and most of them are omitted if empty.

## Code list

| CodeName               | Meaning                | Description                                    | Status  |
| ---------------------- | ---------------------- | ---------------------------------------------- | ------- |
| CodeOK                 | OK                     | Expected result                                | success |
| CodeNotFound           | Not Found              | The requested item was not found on the server | error   |
| CodeCouldNotDecodeJSON | Invalid JSON           | Could not decode provided json : invalid json  | error   |
| CodeDatabaseError      | Database Error         | Some error occured with the database           | error   |
| CodeNotImplementedYet  | Method not implemented | This endpoint is not implemented yet           | error   |
| 999      | Not Implemented Yet | This endpoint is not available yet             | error   |
