# APP Server API

## Request relacionadas con usuarios
### /users/login
* Request Type: GET
* Content-Type: {application/json}
* Parameters
1. user (username / email)
2. password
* Response:
1. errorNum
2. message
3. payload:
3.1 token

### /users/create
* Request Type: POST
* Content-Type: {application/json}
* Parameters
1. user (username / email)
2. name (full name)
3. password
* Response (payload):
1. payload
1.1 -