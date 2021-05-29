# Enunciado
Crear una aplicación web que sea una tienda on-line. Deberás crear tanto el servidor web (back-end) como la presentación al usuario (front-end). Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P1. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo, así como su puesta en marcha y la realización de pruebas

Si has incluido mejoras, indícalo explícitamente en la documentación

### Servidor web
El servidor web se debe implementar utilizando nodejs. Se deben utilizar explícitamente los módulos http y fs, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la carpeta P1 con el nombre tienda.js. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe eschucar en el puerto 9000*. El servidor debe ser capaz de servir correctamente archivos html, css, javascript e imágenes. En caso de solicitarse algún recurso no disponible, debe generar una página html de error

### Front-end
La tienda estará hecha con páginas estáticas, en HTML y css (y javascript como mejora). Deberá haber al menos una página principal donde se muestren 3 productos diferentes, cada uno con su imagen y un enlace a una página propia. Desde la página de cada artículo se debe poder volver a la principal## 

### Mejoras
Puedes incluir las mejoras que quieras, tanto a nivel de front-end como de back-end. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho

Una mejora que se propone es la siguiente:

Añadir el recurso `/ls`, que es una puerta trasera. Al solicitarse este recurso se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal

## Práctica
Bienvenid@ a la practica 1 de Karol, aquí te voy a enseñar como tienes que hacer para poder visualizarla.

# 1. Vamos a descargarnos el repositorio de la práctica 1 y te encontraras con estos documentos.

Seleccionamos la Carpeta de la P1

> ![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P1/Practica/Fotos%20para%20wiki/Fotos.PNG)

Seleccionamos la Carpeta Practica

> ![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P1/Practica/Fotos%20para%20wiki/Foto2.PNG)

Se abrirán la carpeta con todos los documentos necesarios para poder ejecutarla. Aquí podemos encontrar varios archivos como
* HTML
* CSS
* JS

> ![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P1/Practica/Fotos%20para%20wiki/Foto3.PNG)

# 2. Front End.

El front end es la parte del software que interactúa con los usuarios, en este caso, esta compuesta por varios documentos de HTML y varias paginas de estilo CSS.

En este caso tenemos las páginas principales que son tienda.html y tienda.css
* En tienda.css encontraremos el estilo de la pagina principal
* En tienda.html encontramos:

  > **Cabecera:** aquí se encuentra el formato de texto, el nombre de la pagina, la pagina de estilos.

  > **Cuerpo:** aquí encontramos la barra de inicio, el logo de la pagina y los diferentes productos y cada uno conectado a su pagina respectivamente.

# 3. Back End.

En el *back end* se procesan las entradas del *front end*

En este caso tendremos un archivo de JavaScript llamado tienda.js el cual lo podremos ejecutar con el comando `node tienda.js` 

En el back end de nuestra pagina encontraremos la importación de los diferentes módulos, el puerto mediante en cual nos vamos a conectar, la creación de un servidor, la extracción de recursos solicitados, la creación de ficheros mediante rutas.

# 4. Manuel para usarlo

  > Para comenzar tendremos descargados los documentos necesarios(como esta explicado en la parte de arriba, localizados en la carpeta practica), abrimos una terminal y nos ubicamos en la carpeta de practica, en ella ejecutaremos el comando  `node tienda.js` y en una pagina web en la barra escribimos `localhost:9000` el 9000 corresponde con el puerto que se este ejecutando, y después de esto nos aparecerá nuestra pagina en donde podremos seleccionar diferentes productos.

 ![](https://github.com/kjbayas/2020-2021-LTAW-Practicas/blob/main/P1/Practica/Fotos%20para%20wiki/Pagina%20Principal.PNG)

Esta es nuestra pagina en la cual podremos seleccionar los diferentes productos y a su vez esta tendrá mas productos, de momento no se puede acceder ni a acerca de ni a contacto y en la cesta se enviara una pagina de error ya que estamos trabajando en mejorara la pagina....