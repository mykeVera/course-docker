/---------- EJECUTANDO LINUX ----------/

docker run ubuntu:latest -------------------------------------- bucas si tienes ubuntu en tu maquina para ejecutarlo, de lo contrario la descargar y luego la ejecuta

docker image ls ----------------------------------------------- lista todas las imagenes de docker

docker ps ----------------------------------------------------- procesos corriendo con docker

docker ps -a -------------------------------------------------- muestra los contenedores que estan detenidos

docker run -it ubuntu ----------------------------------------- nos muestra la shell


/---------- GESTION DE PAQUETES ----------/

apt update ---------------------------------------------------- sincronizar la base de datos de paquetes disponibles para actualizar

apt install nano ---------------------------------------------- instalacion de nano que es un editor de texto


/---------- NAVEGANDO SISTEMA DE ARCHIVOS ----------/

ls ------------------------------------------------------------ muestra el listado de carpetas desde la raiz

ls -1 --------------------------------------------------------- listado de arriba hacia abajo

ls -l --------------------------------------------------------- listado de archivos y directorios pero con mas información

ls var -------------------------------------------------------- muestra todo el contenido de este directorio "var"

cd var -------------------------------------------------------- entrar dentro del directorio "var"

cd ~ ---------------------------------------------------------- estando en cualquier direcorio, este es un atajo para ir directamente a root


/---------- GESTION DE ARCHIVOS Y DIRECTORIOS ----------/

mkdir directorioA --------------------------------------------- creacion del directorio "directorioA"

mv directorioA/ holamundo ------------------------------------- cambiamos el nombre del directorio a "holamundo"

touch holamundo.txt a1.txt a2.txt ----------------------------- creacion de arhivos

rm holamundo.txt a2.txt --------------------------------------- eliminacion de archivos


/---------- EDITANDO Y VISUALIZANDO ARCHIVOS ----------/

nano archivo.txt ---------------------------------------------- abrimos el editor nano para editar dicho archivo

cat archivo.txt ----------------------------------------------- nos muestra el contenido del archivo

more archivo_grande.txt --------------------------------------- ver muchas lineas de texto, donde nos muestra el porcentaje de visibilidad, puede dejar avanzar

head -n 5 archivo_grande.txt ---------------------------------- nos muestra solo las primeras 5 lineas

tail -n 2 archivo_grande.txt ---------------------------------- nos muestra las ultimas 2 lineas


/---------- REDIRECCIONES ----------/

cat archivo.txt > archivo2.txt -------------------------------- para enviar el contenido a otro archivo

cat archivo.txt archivo2.txt > nuevo.txt ---------------------- enviar ambos contenidos a un nuevo archivo

echo "Mike Vera" > datos.txt ---------------------------------- envia el texto a un archivo

ls -al /etc/ > listado.txt ------------------------------------ tambien se puede enviar un listado a un archivo

Nota: Si enviamos otros datos a un mismos archivo, estos quedan reemplazados, no agregados. Si quisieramos agregar datos al final del archivo sin perder el contenido actual, tenemos que usar el operador de redireccionamiento 2 veces

echo "Ing. de Sistemas" >> datos.txt -------------------------- agrega datos al final del archivo

ls -al noexiste.txt ------------------------------------------- intentamos enviar datos a un archivo no existente y da error

ls -al noexiste.txt 2> listado.txt ---------------------------- con el operador "2>", enviamos la salida de este error al archivo listado.txt

ls -al noexiste.txt > listado.txt 2>&1 ------------------------ con el operador al final de "2>&1" indicamos que los mensajes de existo y error se envien al archivo anterior


/---------- BUSQUEDA DE TEXTO ----------/

grep: global regular expression print

grep Hola archivo.txt ----------------------------------------- Nos devuelve la linea donde esta este texto, ademas de resaltado, recordar que linux es CASE SENSITIVE, si lo buscaramos con "h" minuscula, no lo encontraria.

grep -i Hola archivo.txt -------------------------------------- Podemos escribir con minuscula o mayuscula, da lo mismo

grep -i Hola archivo.txt archivo2.txt ------------------------- Nos busca el texto en multiples archivos que le indiquemos

grep -i Hola *.txt -------------------------------------------- buscar en todos los archivos que tengan la extension .txt

grep -i Hola archi*.txt --------------------------------------- buscar en todos los archivos que empiecen con la palabra "archi" y q ademas tengan la extension .txt

grep -ir Hola . ----------------------------------------------- buscar en todo un directorio


/---------- BUSQUEDA DE ARCHIVOS Y DIRECTORIOS ----------/

find ---------------------------------------------------------- buscar donde nos encontramos

Nota: los archivos q contienen un punto antes, son archivos ocultos en el sistema

ls -al -------------------------------------------------------- muestra todos los archivos y directorio en una lista ordenada

find /etc/ ---------------------------------------------------- muestra todos los directorios y el contenido de estos

find /etc -type d --------------------------------------------- solo buscar directorios

find /etc -type f --------------------------------------------- solo buscar archivos

find /etc -type f -name "a*" ---------------------------------- busca archivos q empiecen con la palabra "a", recordar el CASE SENSITIVE

find /etc -type f -iname "a*" --------------------------------- ignora el CASE SENSITIVE

find / -type f -iname "*.log" --------------------------------- buscar en la raiz todos los archivos que tengan la extension .log


/---------- ENCADENANDO COMANDOS ----------/

mkdir holamundo ; cd holamundo ; echo "listo" ----------------- crea un directorio, nos vamos a ese directorio e imprime el texto de echo, se ejecutan todas las instrucciones si o si

mkdir holamundo && cd holamundo && echo "listo" --------------- si en el camino (izq -> der) hay algun error de alguna instruccion, todo lo demas no se procesa.

mkdir holamundo || cd holamundo || echo "listo" --------------- ejecutar todo asi el de la izquierda falle


/---------- VARIABLES DE ENTORNO ----------/

env ----------------------------------------------------------- muestra un listado de muchas variables de entorno

echo $PATH ---------------------------------------------------- muestra el valor de la variable de entorno PATH

printenv PATH ------------------------------------------------- imprime el valor de la misma variable

echo "echo hola mundo!" > /bin/holamundo ---------------------- si intentamos ejecutar en la consola "holamundo" nos da "Permission denied"

chmod +x /bin/holamundo --------------------------------------- damos acceso para ejecutar este archivo

export HOLAMUNDO="soy una variable de entorno" ---------------- creamos una nueva variable de entorno, pero no persiste entre sesiones

docker ps -a -------------------------------------------------- muestra los contenedores de docker

docker start -i [2fe] ----------------------------------------- iniciar el contenedor especifico indicando los 3 primeros digitos del ID, si en caso existirera otro con los 3 digitos iguales, se le pase un cuarto digito, y asi sucesivamente

echo HOLAMUNDO="la variable de entorno" >> .bashrc ------------ enviar al final la variable en este archivo, pero tenemos q editarla con nano porque le quita las comillas dobles y tenemos que volver a agregarselas


/---------- GESTION DE PROCESOS ----------/

ps ------------------------------------------------------------ nos muestra 4 columnas, identificador del proceso, el numero de la terminal, tiempo que esta utilizando de procesamiento de nuestro procesador, nombre del proceso

sleep 2 ------------------------------------------------------- duerme la termina por la cantidad de segundos que indiquemos

sleep 500 & --------------------------------------------------- duerme la termina por 500 segundos y luego lo envia a segundo plano con "&"

jobs ---------------------------------------------------------- verificamos las aplicaciones que estan corriendo en segundo plano

fg %[numero_idenfificador_entre_corchetes] -------------------- retomar el control de un proceso

kill [numero_id] ---------------------------------------------- matar el proceso


/---------- GESTION DE USUARIOS ----------/

useradd -m felipe --------------------------------------------- para crear un usuario nuevo

usermod -s /bin/bash felipe ----------------------------------- para cambiar la shell para bash

su felipe ----------------------------------------------------- cambiar de usuario a felipe

userdel felipe ------------------------------------------------ eliminar el usuario

docker exec -it -u felipe [2fe] bash -------------------------- ingresar a un contenedor (siempre y cuando se encuentre corriendo), -it es de forma interactivo, -u es para indicar el usuario felipe, se tiene q indicar el ID del contenedor, y de manera opcional se indica la shell, en este caso bash


/---------- GESTION DE GRUPOS ----------/

groups felipe -------------------------------------------------- vemos los grupos a los que pertenece el usuario felipe

Nota: cada vez q se crea un usuario, se le crea por defecto un grupo con su propio nombre, el cual esta vinculado con este

groupadd devs -------------------------------------------------- crear un grupo nuevo, en este caso el nombre del grupo es devs, este lo podemos verificar en cat /etc/group

usermod -G devs felipe ----------------------------------------- se agrega a este grupo el usuario de felipe


/---------- PERMISOS ----------/

echo "echo hola mundo" > archivo.sh ---------------------------- rediririgimos el texto a dicho archivo

./archivo ------------------------------------------------------ intentamos ejecutar este archivo, pero no dice: Permission denied

chmod u+x archivo.sh ------------------------------------------- dandole permisos de ejecucion al usuario para ejecutar dicho archivo

chmod g+xw archivo.sh ------------------------------------------ dandole permisos de ejecucion y lectura al grupo del usuario para dicho archivo

chmod o+xw archivo.sh ------------------------------------------ dandole permisos de ejecucion y lectura al resto de los demas usuarios

chmod o-xrw archivo.sh ----------------------------------------- quitandole permisos de ejecucion, lectura y escritura a todos los demas usuarios

chmod u-w,g-wr,o+x archivo.sh ---------------------------------- indicando en un solo comando permisos para u(usuario), g(grupo), o(otros) sobre un archivo en especifico

