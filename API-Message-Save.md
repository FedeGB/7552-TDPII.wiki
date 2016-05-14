## Descripción
Obtener todos los mensajes que existen

## URI del recurso
/messages
### Información del recurso
**Tipo de request:** GET
### Parámetros
No
### Respuesta
**Content-Type:** _application/json_<br>
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  



------------------------------------

## Descripción
Enviar un mensaje a cierta conversación.
## URI del recurso
/messages
### Información del recurso
**Tipo de request:** POST
### Parámetros
**user1** - ID del usuario (username)<br>
**user2** - ID del usuario (username)<br>
**data** - mensaje a enviar  
### Respuesta
**Content-Type:** _application/json_<br>
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
