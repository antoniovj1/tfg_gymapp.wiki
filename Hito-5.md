# Despliegue IaaS
## 1. Conexión SSH
Para realizar la conexión SSH, en primer lugar debemos crear una pareja de claves, para ello podemos usar el comando 
`ssh-keygen`. Un vez que tenemos las claves, en GCE, nos dirigimos a Compute Engine -> Metadatos -> Claves SSH y subimos la clave **PÚBLICA** que hemos generado. 

[![9.png](https://s20.postimg.org/h4yn3057h/image.png)](https://postimg.org/image/shb8ksdw9/)

## 2. Credenciales
Para obtener las credenciales necesarias, seguimos los siguientes pasos:
   1. Creamos un proyecto y cogemos su ID ( se puede ver en el panel de control) **PROJECT_ID**:
     [![7.png](https://s20.postimg.org/5tvzemycd/image.png)](https://postimg.org/image/dmmn6m4bd/)
  
   2. Activamos la API `Google Compute Engine API` en la consola de APIs:
      [![Sin nombre.jpg](https://s20.postimg.org/n8g7mwvh9/Sin_nombre.jpg)](https://postimg.org/image/vqpnr91zt/)
   
   3. En el panel de administración de APIs vamos a Credenciales -> Crear Credenciales -> Clave de cuenta de Servicio -> JSON, usamos la ruta del archivo para **KEY_LOCATION**. * **MANTENER EN UN LUGAR SEGURO - NO SUBIR A GITHUB** *
[![3.png](https://s20.postimg.org/smezugl7h/image.png)](https://postimg.org/image/e37ut1s2h/)
[![4.png](https://s20.postimg.org/44mw6kin1/image.png)](https://postimg.org/image/qtc36500p/)

   4. En la misma página le damos a `Administra las cuentas de servicio`y obtenemos el email acabado en gserviceaccount.com que corresponde con **CLIENT_EMAIL**

[![5.png](https://s20.postimg.org/cqq5r5un1/image.png)](https://postimg.org/image/48gpmto49/)
[![6.png](https://s20.postimg.org/i3jlj17x9/image.png)](https://postimg.org/image/f9gg5l5qx/)

Con esto ya tenemos todos los valores que necesitamos para la variables de entorno.

## 3. Fabric
Funciones disponibles:

```python
def info_servidor():
    """Muestra informacion del servidor"""
    run ('cat /proc/cpuinfo')
```

```python
def install_app():
    """Clona el repositorio e instala las dependencias"""
    run ('rm -rf infraestructura_virtual_ugr')
    run ('git clone https://github.com/antoniovj1/infraestructura_virtual_ugr.git')
    run ('cd infraestructura_virtual_ugr && npm install')
```

```python
def start_app():
    """Inicia la aplicacion (node,mongo y nginx)"""
    run ('sudo service mongod start')
    run ('sleep 7 && cd infraestructura_virtual_ugr && sudo pm2 start server.js')
    run ('sudo service nginx restart')
```

```python
def restart_app():
    """Reinicia la aplicacion"""
    run ('sudo service nginx restart')
    run ('sudo pm2 restart server')
```

```python
def logs_app():
    """Muestra los logs de la aplicacion"""
    run ('sudo pm2 logs server')
```

```python
def stop_app():
    """Detiene la aplicación"""
    run ('sudo pm2 stop server')
```

```python
def kill_app():
    run ('sudo pm2 delete server')
```

```python
def update_app():
    installApp()
```

```python
def monitoring_pm2():
    """Monitorización app"""
    run ('sudo pm2 monit')
```

```python
def list_pm2():
    """Lista de apps ejecutandose"""
    run ('sudo pm2 list')
```

## 4. Puerto HTTP

Vagrant no nos permite abrir puertos en las máquinas de forma automática [https://github.com/mitchellh/vagrant-google#networks](https://github.com/mitchellh/vagrant-google#networks).

Por lo tanto debemos realizar esto de forma manual, el procedimiento es muy sencillo, nos dirigimos al apartado `Compute Engine -> Instancias de VM" y seleccionamos la instancia que queramos. Una vez seleccionada, le damos a editar y permitimos el tráfico HTTP.
[![8.png](https://s20.postimg.org/6gzhhwkm5/image.png)](https://postimg.org/image/qblj40ztl/)
[![10.png](https://s20.postimg.org/i4tjcg9r1/image.png)](https://postimg.org/image/ng8fx5vtl/)