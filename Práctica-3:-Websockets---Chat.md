![](https://github.com/jorgebarrado/LTAW-Practicas/raw/main/P0/WIKI/Negro%20Blanco%20Fotograf%C3%ADa%20Contabilidad%20Servicio%20Sitio%20Web.png)
# Índice
* [Documentación técnica](#Documentacióntécnica)
* [Manual de usuario](#Manualdeusuario)
* [Mejoras](#Mejoras)
# Documentación técnica
Vamos a explicar la parte técnica de es proyecto por si estas interesado en ponerlo en marcha, realizar pruebas o modificarlo.

## Archivos
|NOMBRE|TIPO DE ARCHIVOS|NUMERO DE ARCHIVOS|INFORMACION|
|---------|-------|------|------|
|node_modules|Carpeta|-|Contiene los módulos instalados en node|
|public|Carpeta|4|El directorio publico que contiene ficheros estáticos|
|server.js -  public/client.js|JavaScript|2|Programa para el servidor web y el cliente (Back end)|
|public/index.html|HTML|1|Pagina principal que ve el usuario (Front end)|
|public/style.css |CSS|1|Para dar estilo a las pagina|
|public/letra/FontsFree-Net-SFProText-Regular.ttf|ttf|1|Fuente que utilizamos|



# Manual de usuario
## Pasos a seguir.
1. Instala en tu ordenador los paquetes de node de los que depende el funcionamiento del Chat. Para ello mete la ruta de la carpeta donde se encuentra tu práctica en la shell y ejecuta los siguientes comandos:
```
npm i websocket
```
```
npm i socket.io
```
```
npm i express
```
```
npm i colors
```

2. Despues escribe en el terminal `node server.js`
3. En un navegador de tu elección introduce la dirección ip del localhost **(127.0.0.1)** con el puerto donde esta escuchando el servidor **(9090)** `127.0.0.1:9090`
3. Ahora ya estas en el chat que lo podrás abrir tantas veces como usuarios quieras conectar
4. En el chat puedes cambiar tu nick o bien no poner nada y se quedara el nick por defecto 'Desconocido'
5. Luego escribe el mensaje que quieras y dale a ENTER para enviarlo al resto de usuarios conectados.
6. Podrás solicitar ciertos recursos especiales escribiendo en la caja de mensajes:
* **/help'** - Mostrar los comandos soportados.
* **/list** - Mostrar el numero de usuarios conectados.
* **/hello** - El servidor te devuelve el saludo.
* **/date** - Mostrar la fecha actual.

Además el chat informara de forma automática las conexiones y desconexiones de otros usuarios y cuando esta escribiendo alguien.

# Mejoras
Se ha trabajado mucho el diseño de cada pagina para que sea más atractivo para el usuario.

* Permitir que los usuarios eligan su nick. 
* Avisar cuando un usuario esta escribiendo.
# Licencia 
![](https://github.com/jorgebarrado/LTAW-Practicas/raw/main/P0/WIKI/licencia.png)
