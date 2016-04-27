## Descripción
Obtener información sobre el usuario de la sesión
## URI del recurso
/users/get
### Información del recurso
**Tipo de request:** GET
### Parámetros
**username** - ID del usuario (mail del usuario)<br>
### Respuesta
**Content-Type:** _application/json_<br>
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
1. **name**  
2. **username**  
3. **latitud**  
4. **longitude**  
5. **perfilImage**  
(Completar los que falten)
