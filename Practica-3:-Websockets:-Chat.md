# Enunciado
Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y anunciará al resto de participantes que se ha conectado alguien nuevo

Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node

Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)

  * /help: Mostrará una lista con todos los comandos soportados
  * /list: Devolverá el número de usuarios conectados
  * /hello: El servidor nos devolverá el saludo
  * /date: Nos devolverá la fecha

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensajes que no sean comandos sí los re-enviará a los participantes del chat

Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P3. Si haces mejoras, índicalas explícitamente en la documentación

## Mejoras
Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

   * Incluir sonidos cuando se reciben mensajes
   * Permitir que los usuarios tengan nicknames
   * Añadir la funcionalidad de "El usuario x está escribiendo..."
   * Mostrar los usuarios que están conectados
   * Mensajes directos entre usuarios

# Práctica

Bienvenid@ a la practica 3 de Karol, aquí te voy a enseñar como tienes que hacer para poder visualizarla y ejecutarla.

### 1. Descargar documentos necesarios 
En este caso nos el ubicamos repositorio de la práctica 3 y nos encontraremos con estos documentos.
 * Seleccionamos la Carpeta de la P3 y nos encontramos con lo siguiente.

![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P3/wiki/Captura1.PNG)

### 2. Front End

En diseño de software el front end es la parte del software que interactúa con los usuarios.
 * La pagina principal se llama *chat.html* y tiene su hoja de etilo *estilo.css*
   * Cabecera: aquí encontraremos el formato del texto, el nombre de la pagina, la conexión con su pagina de estilos, con su conexión con su pagina JS y la biblioteca de socket.io 
   * Cuerpo: aquí encontramos la caja para escribir el nickname, y el mensaje ademas del display donde aparecerán los mensajes enviados. 
```HTML 
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Mi CHAT</title>
    <script src="/socket.io/socket.io.js"></script>
    <script src="client.js" defer></script>
    <link rel="stylesheet" href="estilo.css">
    <link href="https://fonts.googleapis.com/css2?family=Gabriela&display=swap" rel="stylesheet">
  </head>

  <body>
    <div class="container">
      <div class="chat-header">
        <h1>Chat de Karol</h1>
      </div>

      <div class="chat">
        <p id="display"></p>
        <p id="actions"></p>
      </div>

      <div class="write">
        <input type="text" id="username"  placeholder="Nickname" />
        <input type="text" id="message"  placeholder="Type your message" />
        <br>
        <button type="button" id="send">SEND</button>
      </div>
    </div>
  </body>
</html>
```  

 * La pagina de *client.js* es la que se encargara del funcionamiento de los clientes en el navegador: creando websocket, enviando el mensaje en el display, informara de que cliente esta escribiendo y leerá el nickname de cada usuario  

```JavaScript
// DOM
let display = document.getElementById("display");
let message = document.getElementById("message");
let username = document.getElementById("username");
let actions = document.getElementById('actions');

//-- Crear un websocket, estableciendo conexión con el servidor
const socket = io();
//-- Al escribir se envía un mensaje al servidor
message.addEventListener('keypress', function(){
  socket.emit("typing", username.value);
});

socket.on("message", (msg)=>{

  display.innerHTML += '<p style="color:black">' + msg.username + ": " + msg.message + '</p>';
  actions.innerHTML = "";
});
socket.on('hello', function(msg){
  display.innerHTML=`<p><em>${msg} Hello </em></p>`
});
socket.on('bienvenida', function(msg){
  actions.innerHTML=`<p><em>${msg} </em></p>`
});
socket.on('typing', function(msg){
  actions.innerHTML=`<p><em>${msg} esta escribiendo....</em></p>`
});
socket.on('dis', function(msg){
  actions.innerHTML=`<p><em>${msg} se ha ido un usuario</em></p>`
});
socket.on("commands", (msg)=>{
  if (msg.username == username.value) {
    msg.username = "servidor";
    display.innerHTML += '<p style="color:blue">' + msg.username + ": " + msg.message + '</p>';
  }
  actions.innerHTML = ""; 
});
//-- Al apretar el botón se envía un mensaje al servidor
message.onchange = () => {
  if (message.value){
    if (username.value == ""){
      socket.emit("message", {
        message : "Te falta un nick",
        username : "Servidor:"
      });
    }else{
      socket.emit("message", {
        message : message.value,
        username : username.value
      });
    }
  }
  //-- Borrar el mensaje actual
  message.value = "";
}

```


### 3. Back End

En diseño de software el back end es la parte que procesa la entrada desde el front end.
 * En nuestro caso, nuestro archivo de llamara *index.j* y encontraremos:
   * Importación de los módulos necesarios, el puerto, las variables que vamos a utilizar, la creación de una aplicación web con *express*, hacemos el uso de sockets con diferentes eventos tanto para todos como privados entre servidor y cliente.

```JavaScript
const express = require('express')
const app = express()
const http = require('http').Server(app);
const io = require('socket.io')(http);
const PORT = 9000

var users = 0;

// servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});

//-- Página principal
app.get('/', (req, res) => {
  let path = __dirname + '/chat.html';
  res.sendFile(path);
  console.log("Acceso a " + path);
});

//-- El resto de peticiones se interpretan como ficheros estáticos
app.use('/', express.static(__dirname +'/'));

// WEBSOCKETS
io.on('connection', function(socket){
  console.log('--> Usuario conectado . Socket id: ' + socket.id);
  users = users + 1;
  socket.emit('hello', "Bienvenido al Chat, eres el usuario " + users);
  socket.broadcast.emit('bienvenida', 'Nuevo usuario se ha unido a la conversación');
  socket.on('typing',(msg)=>{
    socket.broadcast.emit('typing',msg);
  });
  //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
  socket.on("message", (msg)=> {
    console.log(msg.username + ": " + msg.message);
    if (msg.message[0] == "/") {
        switch (msg.message) {
            case "/help":
              msg.message = "/list, /hello, /date";
              io.emit("commands", msg);
              break;
            case "/list":
              msg.message = "Hay " + users + " usuarios en el chat";
              io.emit("commands", msg);
              break;
            case "/hello":
              msg.message = "Hola estas en el chat de Karol";
              io.emit("commands", msg);
              break;
            case "/date":
              let date = new Date();
              let day = date.getDate();
              let month = date.getMonth() + 1;
              let year = date.getFullYear();
              msg.message = "El día de hoy es: " + day + "/" + month + "/" + year;
              io.emit("commands", msg);
              break;           
            default:
              io.sockets.emit("message", msg);
        }
    }else{
        io.sockets.emit("message", msg);
    }
  });

  socket.on("escritura", (msg)=> {
    socket.broadcast.emit("escritura", msg);
  });

  //-- Usuario desconectado. Imprimir el identificador de su socket
  socket.on('disconnect', function(){
    users = users - 1;
    console.log('Este Usuario se ha desconectado --> Socket id: ' + socket.id);
    socket.broadcast.emit('dis', 'Un usuario ha abandonado la conversación');
  });
});

```

# Manual de Usuario 
Antes de comenzar a utilizar el chat hay que comprobar que tienes  instalado node en caso contrario lo instalaremos `npm i node` al igual que algunas de sus dependencia `npm i websocket` `npm i socket.io` `npm i express` `npm i color`.

Para poder ejecutarlo utilizaremos el comando `node index.js` en este caso será en la terminal donde se encontrara el servidor.

Para poder ejecutar los diferentes cliente abriremos un navegado y escribiremos en la url `localhost:9000` y nos aparecerá la siguiente pagina para poder empezar a utilizarlo 

Terminal
![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P3/wiki/terminal1.PNG)

Pagina Web con un ejemplo
![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P3/wiki/chatunion.PNG) 

Cada vez que se conecte y desconecte un usuario le aparecerá el mensaje a todos los usuarios, pero será un mensaje temporal
![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P3/wiki/chat.PNG)

# Mejoras
 * usuario x esta escribiendo .....
 * usuario con nombre 


