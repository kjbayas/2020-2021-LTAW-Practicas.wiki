# Práctica 4 (ESPECIFICACIONES)

Convertir el servidor de Chat de la práctica 3 en una aplicación Electron nativa. Debe tener una interfaz gráfica que muestre la siguiente información:

* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados
* La URL a la que se conectan los clientes deberá obtener la dirección IP de la máquina en la que se está ejecutando (no valdría dejar la url "cableada" en una cadena)

En la versión básica de la aplicación no hace falta que esté empaquetada. Basta con que arranque al ejecutar npm start

## Mejoras

Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

* Empaquetado de la app, para el sistema operativo que uses
* Mostrar la URL de conexión mediante un código QR en la interfaz gráfica. De esta manera la gente lo puede abrir fácilmente desde sus móviles sin escribir nada
* Mostrar más información del sistema: arquitectura, máquina, directorios...
* Este es un pantallazo de otro servidor de chat en el que se incluye la URL en un código QR:

# Manual de uso
Para poder ejecutar esta práctica omitimos S10 y wiki.

![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P4/wiki/p4.PNG)

* disp. Donde se encuentra el empaquetado de la aplicación.
* package-lock y package. Se encuentran las dependencias del programa.
* index.js. Programa principal del procesado principal de la web (servidor).
* index.html. Archivo html del proceso de renderizado, la interfaz gráfica.
* main.js. Archivo js del proceso de renderizado, la interfaz gráfica.
* style.css. Archivo css del proceso de renderizado, la interfaz gráfica.
* también se encuentran todos los ficheros de la p3

Nuestro proyecto consiste en una aplicación de 'Chat Server' utilizando electron, en el cual encontramos un proceso principal y un proceso de renderizado en el cual se ejecutara la interfaz gráfica.

Lo primero de todo, debes instalar en tu ordenador los paquetes de node de los que depende el funcionamiento del Chat Server. Para ello mete la ruta de la carpeta donde se encuentra tu práctica en la shell y ejecuta los siguientes comandos: `npm i websocket` `npm i socket.io` `npm i express` `npm i electron` 

Después de instalar los paquetes necesarios ejecutamos el siguiente comando `npm start` y se nos ejecutará la aplicación de electron 

![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P4/wiki/img1.PNG)

Los usuarios se conectaran y desconectaran igual que en la práctica anterio, y en este caso del numero de usuarios aumentaran y disminuirán  cuando se conecten y desconecten. 
Los mensajes de los usuarios aparecerán en el chat y tenemos un test que envía a todos para ver que funciona 

![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P4/wiki/img2.PNG) 

![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P4/wiki/img3.PNG)

### Mejoras 
* Empaquetado de la app, para el sistema operativo Windows mediante el comando `npm run dist.`
* Mostrar más información del sistema: Arquitectura, plataforma y directorio

### Mejoras que no se lograron realizar
Mostrar la URL de conexión mediante un código QR en la interfaz gráfica.(Esta comentado porque no lo logre realizar)
