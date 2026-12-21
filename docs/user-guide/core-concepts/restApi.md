---
sidebar_position: 4
---

# REST-API
import Drawio from '@theme/Drawio'

KADAI provides a REST API to interact with the KADAI entities.
For example, you can get metadata of Workbaskets, create new Tasks, update Tasks, etc. 
The path for all requests to KADAI starts with the following:
```
http://localhost:8080/kadai/api/v1/
```
You can make your request by specifying the correct path with the corresponding HTTP method. The entity that the request is working on can be specified as part of the path. For example, the following request returns the Task with the id *TKI:100000000000000000000000000000000000*:
```
GET http://localhost:8080/kadai/api/v1/tasks/TKI:100000000000000000000000000000000000
```
We can also add parameters for filtering or sorting to the request.
The following example filters all Tasks that are READY
and returns them sorted by the key of their Classification:
```
GET http://localhost:8080/kadai/api/v1/tasks?state=READY&sort-by=CLASSIFICATION_KEY
```

## Errors

If a request fails, the response body describes the error:

```json
{
  "error": {
    "key": "INVALID_ARGUMENT",
    "messageVariables": {
      "entity": "Task",
      "field": "name",
      "maxLength": 255,
      "lengthUnit": "CHARACTERS"
    }
  },
  "status": 400,
  "exception": "io.kadai.common.api.exceptions.InvalidFieldLengthException",
  "message": "The value of field 'name' of Task exceeds its maximum length of 255 characters.",
  "path": "/kadai/api/v1/tasks"
}
```

Use the `key` and the `messageVariables` of the `error` to react to an error or to show a message to users.
Responses with a status of `5xx` (server errors) contain neither the exception nor its message, so they do not reveal internal details such as SQL statements.
Their `exception` is `null` and their `message` is a generic text. KADAI logs the full exception on the server.

The full documentation of the REST-API can be found [here](https://kadai-io.azurewebsites.net/kadai/swagger-ui/index.html).
