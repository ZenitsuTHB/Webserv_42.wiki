Ejemplo de archivo de configuracion:

server {

    listen 8080;                  # Puerto en el que escucha el servidor
    server_name localhost;         # Nombre del servidor (opcional)
    root ./www;                    # Carpeta donde están los archivos estáticos
    index index.html;               # Archivo predeterminado si se accede a un directorio
    client_max_body_size 10M;       # Límite del tamaño de las solicitudes

    error_page 404 /errors/404.html;
    error_page 500 /errors/500.html;

    location / {
        allow_methods GET POST DELETE;  # Métodos permitidos en esta ruta
        autoindex on;                  # Mostrar lista de archivos si no hay index.html
    }

    location /upload {
        allow_methods POST;
        upload_store ./uploads;        # Carpeta donde se guardan los archivos subidos
    }

    location /cgi-bin/ {
        cgi_pass /usr/bin/python3;      # Ejecutar scripts con Python
        allow_methods GET POST;
    }
}

server {

    listen 9090;                       # Otro servidor en un puerto diferente
    root ./site2;
    index home.html;
}

// File configuration requisitos minimos

- Puerto de escucha (listen) -> Definir en que puerto escucha el servidor
- Raiz del servidor (root) -> ubicacion de los archivos estaticos
- Archivo por defecto (index) -> Archivo que se devuelve si se accede a un directorio
- Metodos HTTP permitidos (allow_methods) -> indicar i permiten GET, POST, DELETE
- Limite de size de solicitud (client_max_body_size) -> Evita cargas excesivas
- Paginas de error (error_page) -> Definir que paginas mostart en errores comunes (404, 500)
- Soporte para CGI (cgi_pass) -> Definir que ejecutable se usa para procesa scripts CGI
- Ubicacion archivos subidos (upload_store) -> Si se premite POST, se neceista un directorio dode guardar los archivos subidos
- Manejo de directorios (autoindex) -> Indica si se listan archivos cuando no hay index.html

// Ejemplo configuracion minima

server {

    listen 8080;
    root ./www;
    index index.html;
    allow_methods GET POST DELETE;
    client_max_body_size 10M;
    error_page 404 /errors/404.html;
    error_page 500 /errors/500.html;

    location /cgi-bin/ {
        cgi_pass /usr/bin/python3;
        allow_methods GET POST;
    }

    location /upload {
        allow_methods POST;
        upload_store ./uploads;
    }

    location / {
        autoindex on;
    }
}

// Extras que se pueden meter

- Soporte para multiples servidores (server{}) -> permite escuchar en varios puertos
- Definir un nobre de servidor (server_name) -> Asociar dominios o subdominios
- Redirecciones (return 301 ...) -> Para mover contenido o forzar HTTPS
- Configuracion avanzada de CGI (cgi_ext) -> Definir que extensiones pueden ejecutarse como CGI
- Definir multiples archivos index (index index.html index.php;) -> Prioriza diferentes archivos
- Soporte para multiples rutas (location /ruta {...}) -> Configurar opciones especificas para cada directorio
- Tiempo de espera de conexiones (keepalive_timeout) -> Definir cuanto tiempo se mantiene una conexion abierta sin actividad
- Configuraciones especificas para diferentes tipos de archivos (types {...}) -> Definir como manejar extensiones de archivos especificas

// Ejemplo con extras

server {

    listen 8080;
    server_name mywebsite.com;
    root ./www;
    index index.html index.php;
    allow_methods GET POST DELETE;
    client_max_body_size 20M;
    error_page 404 /errors/404.html;
    error_page 500 /errors/500.html;
    keepalive_timeout 30;

    location / {
        autoindex on;
    }

    location /images {
        root ./assets;
    }

    location /old-page {
        return 301 /new-page;
    }

    location /cgi-bin/ {
        cgi_pass /usr/bin/python3;
        allow_methods GET POST;
        cgi_ext .py .pl .php;
    }

    location /upload {
        allow_methods POST;
        upload_store ./uploads;
    }
}

