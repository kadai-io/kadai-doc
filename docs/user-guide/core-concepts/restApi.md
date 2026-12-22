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

Responses do not reveal internal details such as Java method signatures or SQL statements:

* `exception` and the exception's own `message` are only returned for KADAI's own exceptions.
* For other exceptions, e.g. those of the JDK, of Spring or of another library, the response has no `exception` and its `message` is a generic or purpose-built text.
* Responses with a status of `5xx` (server errors) have no `exception` and a generic `message`, even for KADAI's own exceptions.

KADAI logs the full exception on the server.

### Malformed query parameters

If the value of a query parameter cannot be read, the request is answered with `400 Bad Request` and the error key `QUERY_PARAMETER_MALFORMED`.
For example, `GET http://localhost:8080/kadai/api/v1/tasks?state=FOO` returns:

```json
{
  "error": {
    "key": "QUERY_PARAMETER_MALFORMED",
    "messageVariables": {
      "malformedQueryParameters": [
        {
          "queryParameter": "state",
          "actualValue": "FOO",
          "expectedValues": ["READY", "CLAIMED", "READY_FOR_REVIEW", "IN_REVIEW", "COMPLETED", "CANCELLED", "TERMINATED"]
        }
      ]
    }
  },
  "status": 400,
  "message": "Malformed query parameter(s): 'state'",
  "path": "/kadai/api/v1/tasks"
}
```

`expectedValues` lists the allowed values of a parameter with a fixed set of values.
It is empty for all other parameters, e.g. for a malformed timestamp, number or JSON value.

Endpoints which list entities, e.g. Tasks or Workbaskets, reject query parameters they do not know with the error key `INVALID_ARGUMENT`.

The full documentation of the REST-API can be found [here](https://kadai-io.azurewebsites.net/kadai/swagger-ui/index.html).
