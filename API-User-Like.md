## Descripción
Enviar aceptación (like) o rechazo (not like) de un usuario "candidato".
## URI del recurso
/users/like
### Información del recurso
**Tipo de request:** POST
### Parámetros
**user1** - ID del usuario que envia si acepta o rechaza (username)  
**user2** - ID del usuario, aceptado o rechazado (username)  
**like** - Aceptación o rechazo (boolean)
### Respuesta
**Content-Type:** _application/json_<br>
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  

