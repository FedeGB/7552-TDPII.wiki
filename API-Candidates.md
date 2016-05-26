## Descripcion
Obtener candidatos para un usuario especifico: /candidates/username
### URI del recurso
/candidates/username
### Información del recurso
**Tipo de request:** GET
### Parámetros
**username** - ID del usuario (mail del usuario)<br>
# Respuesta
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
0. **candidates**: es un arrayJson que contiene varios usuarios candidatos con lo siguiente:  
1. **id**  
2. **name**  
3. **alias**  
4. **email**  
5. **photo_profile**
6. **interests**  
7. **location**

Ejemplo de payload!

```json
{ 
"candidates":[  
   {  
   "id": 1,  
   "name": "usuario",  
   "alias": "not a user",  
   "email": "usuario@usuario.com",  
   "photo_profile": "< base_64 >",  
   "sex" : "male",  
   "interests": [  
      {"category": "music/band", "value": "michael jackson"},  
      {"category": "music/band", "value": "pearl jam"},  
      {"category": "outdoors", "value": "running"}  
   ],  
   "location": {"latitude": -121.45356, "longitude": 46.51119}  
   }]  
}
