
## Descripcion
Obtener información sobre todos los usuarios de la sesión
### URI del recurso
/users
### Información del recurso
**Tipo de request:** GET
### Parámetros
No
### Respuesta
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
1. **id**  
2. **name**  
3. **alias**  
4. **email**  
5. **photo_profile**
6. **interests**  
7. **location**

Ejemplo de la respuesta:
```json

{
  "errorNum": 0,
  "message": "",
  "metadata": {
    "size": 1
  },
  "payload": {
    "Users": [
      {
        "latitude": 0,
        "longitude": 0,
        "matches": [],
        "name": "juan",
        "password": "hola",
        "perfilImage": "",
        "token": "juanmahola",
        "username": "juanma"
      }
    ]
  }
}
```
------------------------------------

## Descripcion
Dar de alta a un usuario nuevo 
### URI del recurso
/users
### Información del recurso
**Tipo de request:** POST
### Parámetros
username, name, password
Ejemplo: {"username":"juanma", "name": "juan", "password":"hola", "sex":"M"}  
Sex puede ser "M" o "W"  
### Respuesta
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
1. **id**  
2. **name**  
3. **alias**  
4. **email**  
5. **photo_profile**
6. **interests**  
7. **location**

Ejemplo de la respuesta:
```json
{
  "errorNum": 0,
  "message": "Registered",
  "metadata": {
    "size": 0
  },
  "payload": 0
}
```
------------------------------------

## Descripcion
Obtener usuario especifico: /users/username
### URI del recurso
/users/username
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
}
```

------------------------------------

## Descripcion
Editar usuario especifico /users/username
### URI del recurso
/users/username
### Información del recurso
**Tipo de request:** PUT
### Parámetros
**username** - ID del usuario (mail del usuario) **Requierido**<br>
### Respuesta
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
1. **id**  
2. **name**  
3. **alias**  
4. **email**  
5. **photo_profile**
6. **interests**  
7. **location**  
Ejemplo de PUT parametros de body de PUT request:  
```json
{
"username": "username",
"name": "usuario",
"alias": "not a user",
"email": "usuario@usuario.com",
"sex": "M",
"age": 30,
"photo_profile": "< base_64 >",
"interests": [{
	"category": "music / band",
	"value": "radiohead"
	}, {
	"category": "music / band",
	"value": "pearl jam"
	}, {
	"category": "outdoors",
	"value": "running"
	}],
"location": { 
        "latitude": -121.45356,
        "longitude": 46.51119
        }
}
```
------------------------------------

## Descripcion
Elimitar usuario especifico /users/username
# URI del recurso
/users/username
# Información del recurso
**Tipo de request:** DELETE
# Parámetros
**username** - ID del usuario (mail del usuario)<br>
# Respuesta
**errorNum** - código de error (0 indica success)<br>
**message** - mensaje asociado al código de error<br>
**_metadata:_** - Información de metadata sobre la respuesta  
1. **size** - Cantidad de elementos devueltos en el _payload_  
**_payload:_** - Elementos pertinentes a devolver (si no necesita devolver nada éste esta vacio)  
1. **id**  
2. **name**  
3. **alias**  
4. **email**  
5. **photo_profile**
6. **interests**  
7. **location**  
Ejemplo de body de Delete request
```json
{
    "username":"ff5"
}
```