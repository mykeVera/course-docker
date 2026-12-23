/---------- ELIGIENDO LA IMAGEN CORRECTA ----------/

FROM node:27.0.0-alpha.0.3.0-alpine3.25 ----------------------------------------------- siempre se debe elegir una imagen de docker hub que tenga versionado, ya que si no lo tiene podemos tener problemas futuros.

docker build -t app-react . ----------------------------------------------------------- con este comando construimos nuestra imagen

docker run -it app-react sh ----------------------------------------------------------- ejecutar nuestro contenedor de manera interactiva


/---------- COPIANDO ARCHIVOS ----------/

COPY package*.json README.md /app/ ---------------------------------------------------- COPY sirve para indicar q archivos se copian en que ruta, en este caso, es multiples archivos, package+ para indicar package.json y package-lock.json, pero si al final de la ruta considerar un "/", si no da error.

COPY . /app --------------------------------------------------------------------------- para copiar el repo

WORKDIR /app/ ------------------------------------------------------------------------- para indicar de forma general la ruta donde estoy generando, ya no es necesario pasarselo a COPY, se reemplaza por un punto (COPY . .)

ADD http://ww.miweb.com/archivos . ---------------------------------------------------- para copiar tambien archivos, puede aceptar URL's, archivos comprimidos (add lo descomprime)


/---------- EXCLUIR ARCHIVOS ----------/

.dockerignore ------------------------------------------------------------------------- creando este archivo podemos ignorar archivos o directorios como /node_modules


/---------- COMANDOS RUN ----------/

RUN npm install ----------------------------------------------------------------------- para ejecutar instrucciones apenas se levante docker (despues de copiar archivos)


/---------- ACELERANDO IMAGENES ----------/

COPY package*.json . ------------------------------------------------------------------ como una forma de optimizar la generación de imagenes, justo despue de WORKDIR


/---------- VARIABLES DE ENTORNO ----------/

ENV API=https://apiv1.miweb.com ------------------------------------------------------- para agregar una variable de entorno de algun servicio


/---------- COMANDOS CMD ----------/

CMD ["npm", "run", "dev"] ------------------------------------------------------------- CMD es un comando cuano se inician los contenedores, a diferencia de RUN, este es un comando que se ejecuta cuando se estan construyendo las imagenes


/---------- PUERTOS ----------/

EXPOSE 5173 --------------------------------------------------------------------------- para indicar de manera informativa o documentaria que ese puerto es el que se usaria, EXPOSE no expone el puerto en realidad


/---------- USUARIOS ----------/

RUN addgroup react && adduser -S -G react react --------------------------------------- para crear un usuario que manipule nuesta aplicación, no queremos el usuario root por temas de seguridad

USER react ---------------------------------------------------------------------------- para indicar que se use el usuario react q acabamos de crear

COPY --chown=react ... ---------------------------------------------------------------- para indicarle que cuando copie estas imagenes les cambie los permisos al usuario q creamos antes (en este caso react)


/---------- ELIMINAR IMAGENES ----------/

docker image rm [id_imagen_3_digitos_iniciales] --------------------------------------- para eliminar una imagen en particular


/---------- ETIQUETAS ----------/

docker build -t app:1 . --------------------------------------------------------------- caso nueva imagen: para indicar despues de los dos puntos un verionado, puede ser "3.1.2" o nombre como "astra", en este caso esta como "1", q hace referencia a la primera versión, no dejarla como "latest", aunq solo sea informativo

docker image tag app:1 app:2 ---------------------------------------------------------- caso renombrar tag o etiqueta


/---------- PUBLICANDO IMAGENES ----------/

docker image tag app:2 mikevera/app:2 ------------------------------------------------- a manera de recomendacion es importante cambiar la etiqueta de la imagen segun tu usuario en docker hub, en este caso cambiamos de esta manera

docker push mikevera/app:2 ------------------------------------------------------------ subiendo la imagen a dockerhub


/---------- GUARDAR Y COMPARTIR IMAGENES ----------/

docker image save -o app.tar mikevera/app:3 ------------------------------------------- para guardar de manera comprimida la imagen en tu ordenador

docker image load -i app.tar ---------------------------------------------------------- para cargar la imagen dentro de docker