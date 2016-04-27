## Descripción
Hacer login a un usuario para poder utilizar los recursos que exigen autenticación de la API.
## URI del recurso
/users/login
### Información del recurso
**Tipo de request:** GET
### Parámetros
**user** - ID del usuario (mail del usuario)<br>
**password**
### Respuesta
**Content-Type:** _application/json_<br>
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
1. **token** - Token para autenticarse con la API
