## Descripción
Devuelve la conversación entre dos usuarios
## URI del recurso
/conversations/get
### Información del recurso
**Tipo de request:** GET
### Parámetros
**user1** - ID del usuario host (username)<br>
**user2** - ID del usuario guest (username)<br>
### Respuesta
**Content-Type:** _application/json_<br>
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
1. **messages** - Json Array con los mensajes de la conversación.  
Estos mensajes contienen:  
* sender
* receptor
* id
* data
* date