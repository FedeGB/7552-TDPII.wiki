# APP Server API

## Request relacionadas con usuarios
### /users/login
* Request Type: GET
* Content-Type: {application/json}
* Parameters
1. user (username / email)
2. password
* Response:
** errorNum
** message
** payload:
1. token

### /users/create
* Request Type: POST
* Content-Type: {application/json}
* Parameters
1. user (username / email)
2. name (full name)
3. password
*Response (payload):
1. -