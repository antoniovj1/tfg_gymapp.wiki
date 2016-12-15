# API
Se dispone de una API RESTful para almacenar y extraer información de los entrenamientos.

> Para comprobar si la API está funcionando puede hacerse uso de la url /api/test

## API Auth
### POST /api/authentication
Post con los parametros **`username`y `password`**
En caso de que sean correctos se devuelve un **token JWT** en caso contrario un mensaje que indica que ha fallado
**`message: 'fail'`**

># Para el uso de las siguientes rutas es obligatorio estar autenticado, es decir, en todas las peticiones se debe añadir el token obtenido -> ` req.body.token || req.query.token || req.headers['x-access-token']`

## API User
### POST /api/users
Registra un nuevo usuario con los siguientes parámetros (obligatorios *):
```
- username*
- password*
- name
- birthday
- weigth
- height
```
En caso de que no haya problemas devuelve `messaje: 'ok'` en caso contrario un mensaje de error.

### GET /api/users
Devuelve todos los usuarios en formato JSON

### GET /users/:user_id
Devuelve los datos del usuario `user_id`

### PUT /users/:user_id
Actualiza los datos de usuario `user_id`, los posibles parámetros son:
```
- username
- password
- name
- birthday
- weigth
- height
```
En caso de que no haya problemas devuelve `messaje: 'ok'` en caso contrario un mensaje de error.

### DELETE /users/:user_id
Elimina el usuario `user_id`
En caso de que no haya problemas devuelve `messaje: 'ok'` en caso contrario un mensaje de error.


> En desarrollo 
## API Session
## API Exercise
## API Movement
## API Set
