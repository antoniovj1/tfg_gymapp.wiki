# Instalación

## Requisitos
> - [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/)
- [NPM](https://www.npmjs.com/)
- [WebPack](https://webpack.github.io/)

## Pasos para la instalación
1. Entrar en el directorio del proyecto.
2. Instalar las dependencias: `npm install`
3. Ejecutar webpack
4. Iniciar MongoDB
3. Iniciar el servidor: `node server.js`
   - Para desarrollo usar: `nodemon server.js` y `webpack --config ./webpack.config.dev.js --display-error-details --progress --colors --watch
`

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


