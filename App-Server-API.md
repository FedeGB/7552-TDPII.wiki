# APP Server API

## Request relacionadas con usuarios
### /users/login
* **Request Type:** GET
* **Content-Type:** application/json
* **_Request_**
* user (username / email)
* password
* _**Response:**_
* errorNum
* message
* _metadata:_
* size
* _payload:_
* token

### /users/create
* **Request Type:** POST
* **Content-Type:** {application/json}
* **_Request_**
* user (username / email)
* name (full name)
* password
* **_Response:_**
* errorNum
* message
* _metadata:_
* size
* _payload:_

### /users/get
* **Request Type:** GET
* **Content-Type:** application/json
* **_Request_**
user (username / email)
* **Request Header Auth:**
* Authorization: user-token
* _**Response:**_
* errorNum
* message
* _metadata:_
* size
* version
* _payload:_
* username
* password
* name
* ...
