## Descripción
Registrar a un usuario.
## URI del recurso
/users/create
### Información del recurso
**Tipo de request:** POST
### Parámetros
**user** - ID del usuario (mail del usuario)<br>
**password**  
**name** - Nombre completo del usuario
### Respuesta
**Content-Type:** _application/json_<br>
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
