/---------- LIMPIANDO ESPACIO DE TRABAJO ----------/

docker container rm -f $(docker container ls -aq) ----------------------------------------------- para forzar eliminación en bloque todos los contenedores

docker image rm -f $(docker image ls -q) -------------------------------------------------------- para forzar eliminación en bloque todos las imagenes


/---------- JSON VS YAML ----------/

JSON ------------------------------------------------- más utilizado para transferir datos entre distintas maquinas

YAML ------------------------------------------------- se utilizan para archivos de configuración donde se leen una vez y luego ya no son necesarios


/---------- ARCHIVO DOCKER COMPOSE YAML ----------/

Nota: Sirve para definir en un solo archivo todos los contenedores de tu proyecto y cómo se conectan, en lugar de escribir un docker run largo para cada uno.
Además, Compose crea automáticamente una red donde los servicios se encuentran por su nombre. Por eso tu API se conecta con mongodb://db/gamify: db es el nombre del servicio.


/---------- CONSTRUYENDO IMAGENES ----------/

docker compose build --no-cache ------------------------------------- reconstruye las imágenes de todos los servicios desde cero, sin usar la caché de capas.

docker compose down ------------------------------------------------- detiene y borra todo lo que creó docker compose up, incluyendo la red
- No borra las imágenes, así que el próximo up arranca rápido
- No borra los volúmenes con nombre (gamify), así que los datos de Mongo se conservan


/---------- LOGS ----------/

docker compose up --build -d ---------------------------------------- hace tres cosas en un solo comando:
* up: Crea y arranca todos los servicios del compose.yaml
* --build: Reconstruye las imágenes antes de arrancar (usando caché, así que es rápido si no cambió nada)
* -d: Lo deja corriendo en segundo plano (detached) y te devuelve la terminal

docker compose logs ------------------------------------------------- para visualizar los logs que se tienen hasta ese momento.

docker compose logs -ft --------------------------------------------- combina dos opciones:
* -f (follow): Sigue los logs en vivo: se queda escuchando y muestra los nuevos mensajes a medida que llegan
* -t (timestamps): Agrega la fecha y hora a cada línea


/---------- REDES ----------/

docker network ls --------------------------------------------------- muestra el listado de las redes creadas por docker, las inmutables y que es funcionamiento propio de docker son:
* bridge: Red por defecto. Si haces docker run sin indicar red, el contenedor se conecta aquí
* host: El contenedor usa directamente la red de tu máquina anfitrión, sin aislamiento
* none: El contenedor queda sin red, totalmente aislado, no se comunica con nadie


/---------- CONTENEDORES DEPENDIENTES ----------/

Nota: "depends_on" en algun servicio del archivo docker compose define el orden de arranque de los servicios.


/---------- EJECUTANDO TEST ----------/

Servicio en compose.yaml para ejecutar los tests en un contenedor aparte:

api-test:
    image: apps-api
    environment:
      DB_URL: mongodb://db/gamifytest
    volumes:
      - ./backend/app:/app/app
    depends_on:
      - db
    command: npm test

* image: apps-api -------------------------------------------------- reutiliza la imagen ya construida del servicio api (no vuelve a construir)
* DB_URL: .../gamifytest ------------------------------------------- usa otra base de datos para no mezclar datos de prueba con los reales
* command ---------------------------------------------------------- reemplaza el comando por defecto de la imagen (el CMD del Dockerfile). Aquí en vez de levantar la API (npm start) ejecuta npm test

Nota (NO está en el curso, ajuste propio por usar Windows):
En Windows, con el código en D:\, los cambios en los tests no se detectan con "node --test --watch" (el aviso de "archivo cambiado" no llega al contenedor Linux; en Mac/Linux sí). Solución: usar nodemon con -L (polling) en el command:

    command: npx nodemon -L --watch tests --watch app --exec "node --test tests/"

* -L ---------------------------------------------------------------- revisa los archivos cada cierto tiempo en vez de esperar el aviso del sistema
* --watch tests --watch app ----------------------------------------- carpetas que vigila
* --exec "node --test tests/" --------------------------------------- comando que repite al detectar cambios
* En Mac/Linux también funciona igual, solo usa un poco más de CPU (no se nota en proyectos pequeños)
* Requiere también montar los tests como volumen: - ./backend/tests:/app/tests

