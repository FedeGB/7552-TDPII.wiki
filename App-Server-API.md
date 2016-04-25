# APP Server API

## Request relacionadas con usuarios
### /users/login
* Request Type: GET
* Content-Type: application/json
* Request
user (username / email)
password
* _**Response:**_
* errorNum
* message
* _metadata:_
* size
* _payload:_
* token

### /users/create
* Request Type: POST
* Content-Type: {application/json}
* Request
* user (username / email)
* name (full name)
* password
* Response:
* errorNum
* message
* payload:
