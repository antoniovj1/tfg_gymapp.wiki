## Contenedores: Docker

El proyecto se compone de dos contenedores, uno para la base de datos
MongoDB y otro para el servidor Node.js (lo cual permite gran escalabilidad
a la aplicación). Ambos contenedores se enlazan con la opccion `--link`
y usando las variables de entrono que encontramos en el archivo `config.js`

[DockerHub - Proyecto](https://hub.docker.com/r/antoniovj1/infraestructura_virtual_ugr/)

#### 1. Local
Para ejecutar Docker disponemos de un [script](https://github.com/antoniovj1/infraestructura_virtual_ugr/blob/master/docker_build.sh)
Este script crea dos instancias de Docker una con Mongo y otra con el servidor de Node.js del proyecto y luego son enlazadas haciendo uso del comando `--link`.
```
sh docker_build.sh
```

#### 2. DockerHub
Otra forma de crear las instancias de Docker es haciendo uso de DockerHub, para ello se deben ejecutar los siguientes comandos:
```
docker run -d --name mongoDB mongo
docker pull antoniovj1/infraestructura_virtual_ugr
docker run --link=mongoDB:mongodb -it antoniovj1/infraestructura_virtual_ugr
```

### 3. Dockerfile
En este archivo encontramos la configuración de Docker

##### [Dockerfile](https://github.com/antoniovj1/infraestructura_virtual_ugr/blob/master/Dockerfile)

En el archivo se indica que se usa Node.js oficial y que se instalan
los paquetes indicados en `package.json` haciendo uso de NPM
```
FROM node

ADD . /app

WORKDIR /app

RUN npm install
RUN npm install -g nodemon
RUN npm install -g webpack
RUN webpack

EXPOSE 8080

CMD ["nodemon", "server.js"] 
```