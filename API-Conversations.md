## Descripción
Devuelve la conversación entre dos usuarios
### URI del recurso
/conversations
### Información del recurso
**Tipo de request:** GET
### Parámetros
**user1** - ID del usuario host (username)<br>
**user2** - ID del usuario guest (username)<br>
### Respuesta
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

Ejemplo respuesta:
```json
{
  "errorNum": 0,
  "message": "",
  "metadata": {
    "size": 1
  },
  "payload": {
    "messages": [
      {
        "data": "",
        "date": "00:32:44 - 2016/05/31.",
        "id": "0",
        "receptor": "5",
        "sender": "4"
      },
      {
        "data": "hola",
        "date": "00:39:19 - 2016/05/31.",
        "id": "1",
        "receptor": "5",
        "sender": "4"
      }
    ]
  }
}
```  
