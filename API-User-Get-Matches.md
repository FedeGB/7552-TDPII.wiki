## Descripción
Obtener los matches dados del usuario.
## URI del recurso
/users/username/matches
### Información del recurso
**Tipo de request:** GET
### Parámetros
**user** - ID del usuario (mail del usuario)<br>
### Respuesta
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
1. **matches** - Json Array con Matches dados (usernames)  
(Completar los que falten)

Ejemplo de payload!
```json
"payload" : { "matches" : ["juan", "demian", "fede", "bruno"] }
```