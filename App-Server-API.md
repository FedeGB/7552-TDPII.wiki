# APP Server API

## Request relacionadas con usuarios
### /users/login
* Request Type: GET
* Content-Type: {application/json}
* Request
user (username / email)
password
* Response:
* errorNum
* message
* payload:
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
