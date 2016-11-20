# Hito 3 - PaaS


## Despliegue CLI
Para realizar el despliegue ejecutamos las siguientes ordenes:

```
git clone https://github.com/antoniovj1/infraestructura_virtual_ugr.git 
cd infraestructura_virtual_ugr
heroku create infraestructuravirtual
git push heroku master
heroku addons:create mongolab --app infraestructuravirtual
heroku config --app infraestructuravirtual | grep MONGODB_URI
heroku config:set MONGODB_URI=mongodb://URI.....
``` 


## Despliegue manual y uso de CI

 En este hito he realizado un despliegue de el proyecto sobre el Paas Heroku, para ello he seguido los siguientes pasos.

1. Darse de alta en Heroku, para ello simplemente se completa el formulario de alta y se espera a que se active la cuenta.

2. Una vez registrados, accedemos a la web de heroku y creamos una nueva aplicación.

3. Después de esto configuramos un nuevo Pipeline en el que indicamos el repositorio de git que queremos usar y ademas seleccionamos que deseamos un despliegue automático pero esperando a que se pasen los test de Travis CI.

4. Una vez realizado lo anterior accedemos al usuario y nos dirigimos al apartado Billing en el que debemos introducir una tarjeta de crédito para poder instalar extensiones.

5. Con la configuración necesaria, empezamos a hacer uso del comando heroku y mediante las siguientes instrucciones instalamos la extensión mLab, para disponer de una base de datos MongoDB

```
 heroku addons:create mongolab --app infraestructuravirtual
 heroku config --app infraestructuravirtual | grep MONGODB_URI
```

>> (OPCIONAL) Finalmente en caso de que no hayamos realizado la creación de la base de datos mediante la extensión y lo hayamos hecho directamente des de la web de mLab debemos añadir una variable de entorno con clave MONGODB_URI y y valor la URI de la base de datos creada.

```
heroku config:set MONGODB_URI=uri
```

### Con estos pasos realizados, podemos comprobar que el despliegue funciona correctamente en el siguiente enlace. https://infraestructuravirtual.herokuapp.com/