# Hito 2 - Integración continua

La integración la he llevado a cabo haciendo uso de Travis, ya que su configuración es muy sencilla y al estar su uso muy extendido es fácil encontrar información sobre los problemas que pueden surgir.

Para realizar la integración continua, he elaborado una serie de test con `mocha` y `chai`. Estos test realizan una serie de peticiones a la API (POST,GET,PUT y DELETE), para comprobar que se obtienen los resultados esperados. Por ejemplo se comprueba que al hacer un GET de un usuario, se obtienen los datos del usuario indicado o que al hacer un POST se guardan los datos correctamente en la base de datos (si los datos del POST son correctos).

Haciendo uso de un archivo de configuración `.travis.yml` , indicamos a Travis CI como se debe configurar el entorno para realizar los test. Una vez hecho esto ya tenemos en funcionamiento la integración continua, por lo cual cada vez que realicemos cambios en el repositorio se ejecutarán de nuevo los test. Esta configuración es de gran utilidad ya que nos permite asegurarnos de que al realizar modificaciones sobre nuestro proyecto no "romperemos" nada de lo que habíamos realizado con anterioridad, y en caso de que lo hagamos podremos darnos cuenta rápidamente.

A continuación se muestra detalladamente como instalar el proyecto ( haciendo uso de `npm`) y como ejecutar los test.



## Requisitos
> - [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/)
- [NPM](https://www.npmjs.com/)

## Pasos para la instalación
1. Entrar en el directorio del proyecto.
2. Instalar las dependencias: `npm install`
3. Iniciar el servidor: `node server.js`
   - Para desarrollo usar: `nodemon server.js`

## Ejecución de los test
Para ejecutar los test usar la orden `npm test`

## Generación de documentación
Para generar la documentación se necesita el paquete `docco`.
Su instalación puede llevarse a cabo mediante la orden:
```
npm install -g docco
```
Para generar la documentación usar:
```
docco *.js app/models/*.js app/routes/*.js
```


