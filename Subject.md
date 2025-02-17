// Requisitos generales

1- ./webserv [configuration file] or a default path 

	- Configuration file: define como se comporta el servidor (puertos, rutas, opciones...)

2- No puedes usar execve() para lanzar otro servidor como Nginx o Apache

3- El servidor no debe bloquearse nunca

	- Debe de manejar multiples conexiones simultaneamente

4- Uso de 1 poll()

	- Todas las operaciones de entrada/salida deben ser manejadas con poll() o alguna alternativa
	- Incluye la escucha de las conexiones entrantes

5- poll() debe de verificar la lectura y la escritura al mismo tiempo

6- No se pueden hacer operaciones de lectura/esritura sin poll()

	- Antes de cualquier read/write debe de verificarse si el fd esta listo usando poll()

7- No se puede verificar errno despues de read() y/o write()

8- No es necesario utilizar poll() para leer el archivo de configuracion

9- Se permite el uso de macros como FD_SET, FD_CLLR, FD_ISSET, FD_ZERO que sean utilies 
   para manipular fd.

10- Una solicitud nunca debe quedarse colgada indefinidamente

	- Si un cliente deja de responder, el servidor debe cerrar la conexion en un tiempo razonable

11- Tu servidor debe de ser acseible desde cualquier navegador moderno (Chrome, Firefox, Edge...)

12- Comparacion con NGINX

	- Se asume que NGINX cumple con HTTP/1.1 por lo que puedes compararlo con tu servidor para
	ver si funciona

13- Las respuestas HTTP deben de devolver los codigos de estado adecuados(200, 404, 500,...)

14- Si no se proporciona una pagina de error personalizada, el servidor debe mostrar una pagina
	de error generica

15- No se puede usar fork() a menos que sea para ejecutar CGI

	- fork() solo esta permitido para ejecutar scripts CGI como php o python


// Funciones del servidor

16- Debe poder servir como un sitio web estatico

	- Debe ser capaz de entregar archivos HTMLL, CSS, imagenes...

17- Los clientes deben poder subir archivos

	- Debe permitir la subida de archivos mediante POST

18- Soporte para los metodos HTTP GET, POST y DELETE

	- GET: Obtener recursos
	- POST: Enviar datos
	- DELETE: Eliminar recursos

19- El servidor debe ser capaz de manejar multiples solicitudes simultaneamente sin colapsar

20- Soporte para multiples puertos

	- Se pueden configurar multiples puertos en el archivo de configuracion

// Compatibilidad con MacOS

21- Uso de fcntl()

	- En mac write() no funciona igual que en otros sistemas Unix
	- Se puede utilizar fcntl() con los flags:
		- F_SETFL: para cambiar flags de un descriptor
		- O_NONBLOCK: para hacer que un descriptor sea no bloqueante
		- FD_CLOEXEC: para cerrar un descriptor al ejecutar un nuevo proceso
	- No se pueden utilizar otros flags

// Archivo de onfiguracion

22- Inspiracion en NGINX

	- Puedes basarte en la sintaxis de NGINX para definir la configuracion del servidor

23- Opciones configurables

	- Pueros y hosts: Definir en que puertos y direcciones ip escucha el servidor
	- Nombres de servidor: Opcionalmente, definir dominios especificos
	- Servidor por defecto: Si hay varias configuraciones en el mismo puerto, la 
							primera se utilizara como respuesta para solicitudes
							no especificadas.
	- Paginas de error personalizadas: Definir paginas de error personalizadas
	- Limite de size del cuerpo de la solicitud: Para evitar cargas excesivas

24- Configuracionde rutas

	- Metodos HTTP permitidos: Especificar que metodos (GET, POST, DELETE) estan habilitados
								en cada ruta
	- Redirecciones: Premitir redirigir ciertas rutas
	- Directorio raiz: Definir de donde se sirven los archivos
	- Listado de directorios: Activar o desactivar la visualizacion de archivos en un directorio
	- Archivo predeterminado: Si una ruta apunta a un directorio, servir un archivo como index.html
	- Ejecutar CGI: Ejecutar scripts como .php, .py, ...
	- Soporte para POST y GET en CGI: Asegurar la compatibilidad de estos metodos
	- Subida de archivos: Permitir definir rutas donde se puedes subir archivos y especificar
							donde guardarlos

25- Manejo de CGI

	- Cuando un cliente solicita un scrip CGI, el servidor debe ejecutarlo y devolver su salida
	- No debe ejecutar CGI directament, sino pasar el script a un interprete apropiado como php-cgi
	  o python
	- Para solicitudes chunked(transferencias en fragmentos), el servidor debe reconstruir el 
	  cuerpo antes de pasarlo al CGI

26- Como llamar a CGI

	- El CGI debe recibir la ruta completa del archivo solicitado como PATH_INFO
	- Si el CGI no devuelve un Content-Length, el servidor debe asumir que el final de salida es EOF
	- El script debe ejecutarse en el directorio correcto para que las rutas relativas funcionen

27- Soporte para al menos un CGI

	- Debe soportar al menos un interprete CGI(PHP, Phython, etc)

28- Archivos de prueba y onfiguracion

	- Debes proporcionar archivos de configuracion y recursos para demostrar que tu servidor cumple
	con todos los requisitos.
