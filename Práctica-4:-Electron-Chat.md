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
|dist|Carpeta|-|Contiene el empaquetado de la aplicación.|
|node_modules|Carpeta|-|Contiene los módulos instalados en node|
|public|Carpeta|4|El directorio publico que contiene ficheros estáticos igual que la Practica 3|
|index.js|JavaScript|1|Archivo js del proceso de renderizado, la interfaz gráfica.|
|index.html|HTML|1|Archivo html del proceso de renderizado, la interfaz gráfica|
|index.css |CSS|1|Archivo css del proceso de renderizado, la interfaz gráfica|
|main.js|JavaScript|1|Toma el control al arrancar la aplicación y lanza los navegadores, partiendo de server.js de la P3 y añadiendole los modulos y variables para usar electron|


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
```
npm i electron
```
```
npm i ip
```
```
npm i process
```


2. Después escribe en el terminal `npm start` para iniciar el servidor del chat y abrir la aplicacion electron
3. En un navegador de tu elección introduce la dirección ip del localhost **(127.0.0.1)** con el puerto donde esta escuchando el servidor **(9090)** `127.0.0.1:9090`
4. Ahora ya estas en el chat que lo podrás abrir tantas veces como usuarios quieras conectar
5. En el chat puedes cambiar tu nick o bien no poner nada y se quedara el nick por defecto 'Desconocido'
6. Luego escribe el mensaje que quieras y dale a ENTER para enviarlo al resto de usuarios conectados.
7. Podrás solicitar ciertos recursos especiales escribiendo en la caja de mensajes:
* **/help'** - Mostrar los comandos soportados.
* **/list** - Mostrar el numero de usuarios conectados.
* **/hello** - El servidor te devuelve el saludo.
* **/date** - Mostrar la fecha actual.

_Además el chat informara de forma automática las conexiones y desconexiones de otros usuarios y cuando esta escribiendo alguien._

7. Todos los mensajes enviados por los clientes se pueden ver en la aplicación electron, el numero de usuarios conectados y se pude enviar in mensaje a todos los usuarios dando al botón de mensaje

# Mejoras

* Empaquetado de la app para Windows con el comando `npm run dist`.
* Un código QR en la interfaz gráfica para la URL del chat.
* Mostrar información extra del sistema como la arquitectura, plataforma y directorio.

# Licencia 
![](https://github.com/jorgebarrado/LTAW-Practicas/raw/main/P0/WIKI/licencia.png)
