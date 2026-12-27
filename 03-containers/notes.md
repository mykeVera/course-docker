/---------- INICIANDO CONTENEDORES ----------/

docker run ----------------------------------------------------------------------------------- es la combinacion de 3 comandos, docker pull, docker create, docker start

docker create [name_image:tag] --------------------------------------------------------------- crear un contenedor a partir de una imagen con su tag, solo crea no lo ejecuta

docker ps -a --------------------------------------------------------------------------------- para ver los contenedores no ejecutados

docker create --name [name_container] [name_image:tag] --------------------------------------- para darle un nombre especifico al contenedor

docker start [name_container] ---------------------------------------------------------------- para ejecutar un contenedor

docker stop [id_container]|[name_container] -------------------------------------------------- para detener el contenedor, por su id o nombre

docker container prume ----------------------------------------------------------------------- eliminar todos los contenedores que se encuentran detenidos


/---------- LOGS ----------/

docker run -d --name [name_container] [name_image:tag] --------------------------------------- "-d", es para que nos retome el control de la terminal

docker logs [id_container]|[name_container] -------------------------------------------------- para ver los logs de un contenedor por su id o por el nombre del mismo

docker logs -t -n [numero_de_lineas] [name_container] ---------------------------------------- para ver los timestamp y logs


/---------- PUERTOS ----------/

docker run -d -p [port_anfitrion:port_container] --name holarun [id_image] ------------------- para mapear el numero del puerto de la maquina anfitrion al contenedor, con esto si ingresamos al navegador desde la maquina anfitrion http://localhost (no es encesario en este caso indicar el puerto 80 porque es por default), nos aparece muestra la app del contenedor


/---------- DETENIENDO CONTENEDORES ----------/

docker stop [id_container] ------------------------------------------------------------------- para detener contenedores


/---------- ELIMINAR CONTENEDORES ----------/

docker container rm [id_container] ----------------------------------------------------------------------- primero lo tenemos que detener y luego eliminar con esta instrucción, si no, no nos dejará

docker container rm -f [id_container] ------------------------------------------------------------------- forzar eliminar contenedor asi este corriendo


/---------- EJECUTANDO COMANDOS ----------/

docker exec -it [name_container] [shell] ----------------------------------------------------------------- para entrar en un contenedor especifico

docker exec [name_container] ls -------------------------------------------------------------------------- para ejecutar comandos sin necesidad de entrar el contenedor, en este caso, un listado de sus archivos


/---------- VOLUMENES ----------/

docker volume create [name_volume] ----------------------------------------------------------------------- para crear un volumen de datos

docker volume inspect [name_volume] ---------------------------------------------------------------------- para inspeccionar un volumen en especifico

docker run -d -p [port_anfitrion:port_container] -v [name_volumen]:[ruta_container] [name_image:tag] ----- creamos un contenedor que tenga un volumen

docker exec -it [id_container] [shell] ------------------------------------------------------------------- entramos a ese contenedor con la shell de preferencia


/---------- COMPARTIR CODIGO ----------/

docker run -d -p [port_anfitrion:port_container] --name [name_volumen] -v ./:/app/datos [name_image:tag] ---------- corremos docker para que solo se copien los archivos cambiados (carpeta src de la maquina anfirion al src del contenedor)
Nota: Esto no funcionará en windows, solo en linux, es una limitacion de docker en windows, pero esto se soluciona mas adelante con docker-compose.yml


/---------- COPIANDO ARCHIVOS ----------/

docker cp [id_container]:/app/contenedor.txt . --------------------------------------------- copiando un arhivo del contenedor a nuestra maquina anfitrion, en la ruta actual "."

docker cp anfitrion.txt [id_container]:/app/ ----------------------------------------------- copiando un archivo de la maquina anfitrion al contenedor en una ruta especifica