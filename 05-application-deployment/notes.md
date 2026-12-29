/---------- PAR DE LLAVES SSH ----------/

ssh-keygen -t ed25519 -C "email@example.com" ---------------------- crea un par de llaves SSH (privada y pública) para conectarse al servidor sin contraseña
* ssh-keygen: Programa que genera las llaves
* -t ed25519: El tipo de llave: ed25519, el algoritmo moderno recomendado hoy (más seguro y corto que el antiguo RSA)
* -C "email@example.com": Un comentario para identificar la llave. Normalmente se pone tu email, pero puede ser cualquier texto, por ejemplo "laptop-mike"

Nota: Esta llave ya configurada se encuentra en (caso Windows): C:\Users\Mike-PC\.ssh -> archivo con extensión .pub


/---------- SUBIR PROYECTO A GITHUB ----------/

Nota: Configuraron las SSH keys en GitHub (New SSH Key)


/---------- CREAR DOPLET EN DIGITAL OCEAN ----------/

ssh root@[ip_publica_remota] -------------------------------------- para conectarte a la maquina en la nube


/---------- INSTALAR DOCKER MANUALMENTE EN EL DROPLET ----------/

Nota: La imagen "Docker" del Marketplace de Digital Ocean daba error ("The image you selected is no longer available"), por eso se creó el Droplet con Ubuntu 24.04 y se instaló Docker a mano. El resultado es el mismo (la imagen del Marketplace es solo Ubuntu + Docker preinstalado).
* curl -fsSL https://get.docker.com | sh ---------------------------- instala la última versión de Docker con el script oficial (Engine + Compose + Buildx)
* curl -fsSL https://get.docker.com | sh -s -- --version 29.10.2 ---- instala una versión específica de Docker (usamos esta porque es mas precisa)


apt-mark hold docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -------------- congela los paquetes de Docker
Ojo: congelar = no recibir parches de seguridad. En producción se congela y se actualiza a mano de vez en cuando, después de probar la nueva versión.


/---------- CLONANDO PROYECTO EN EL SERVIDOR ----------/

1. En el servidor se genera otra llave SSH (passphrase vacía, para no pedirla en cada git pull):
   ssh-keygen -t ed25519 -C "email@example.com"

2. Mostrar la llave pública para copiarla (si se hizo clear, la llave sigue guardada, solo se vuelve a mostrar):
   cat ~/.ssh/id_ed25519.pub

3. En GitHub -> repo -> Settings -> Deploy keys -> Add deploy key:
   * Title: nombre para identificar el servidor (ej: Digital Ocean Droplet)
   * Key: la llave pública del servidor
   * Allow write access: SIN marcar (solo lectura: clone y pull)

Nota: Deploy key vs SSH key de la cuenta:
* SSH key (cuenta -> Settings -> SSH keys): acceso a TODOS tus repos, lectura y escritura -> se usa en tu PC
* Deploy key (repo -> Settings -> Deploy keys): acceso SOLO a ese repo, solo lectura -> se usa en el servidor

4. Probar la conexión con GitHub (responde "Hi mykeVera/holamundodocker! You've successfully authenticated..."):
   ssh -T git@github.com

5. Clonar con la URL SSH (no HTTPS). La primera vez preguntar "yes" al fingerprint:
   git clone git@github.com:mykeVera/holamundodocker.git
   cd holamundodocker


/---------- LEVANTAR EL PROYECTO EN EL SERVIDOR ----------/

Nota: En producción se usa compose.prod.yaml (igual a compose.yaml pero sin api-test). Con -f se indica el archivo, y hay que ponerlo en TODOS los comandos.

docker compose -f compose.prod.yaml up -d --build -------------- construye y levanta los servicios en segundo plano
docker compose -f compose.prod.yaml ps ------------------------- verifica que estén "running"
docker compose -f compose.prod.yaml down ----------------------- detiene y borra los contenedores

1. URL de la API (frontend): en el servidor "localhost" sería la PC del visitante, hay que usar la IP del Droplet.
   Se crea frontend/.env.local SOLO en el servidor (Vite lo lee por encima de .env y *.local está en .gitignore):
   echo "VITE_API_URL=http://[ip_publica_remota]:3000" > frontend/.env.local
   Así en local se mantiene .env con localhost.
   (Luego se reemplazó por "environment" en cada compose, ver MULTIPLES AMBIENTES)

2. Volver a levantar con --build (el .env se copia dentro de la imagen al construir):
   docker compose -f compose.prod.yaml up -d --build

3. Probar en el navegador: http://[ip_publica_remota] -> ✅ app funcionando en el Droplet

Al terminar de practicar: destruir el Droplet en Digital Ocean (Droplet -> Destroy). Apagarlo no basta, sigue cobrando.

Ojo (NO está en el curso): Mongo publica 27017 sin contraseña -> queda expuesto a internet. Quitar "ports" del servicio db (la API se conecta por la red interna: mongodb://db/...)


/---------- MULTIPLES AMBIENTES ----------/

Nota: Un archivo compose por ambiente, cada uno con su propia URL de la API en "environment" del servicio app:

compose.yaml (desarrollo):
  app:
    environment:
      VITE_API_URL: http://localhost:3000

compose.prod.yaml (producción):
  app:
    environment:
      VITE_API_URL: http://[ip_publica_remota]:3000

docker compose up -d --build ------------------------------------- levanta desarrollo (usa compose.yaml por defecto)
docker compose -f compose.prod.yaml up -d --build ---------------- levanta producción

Así ya no hace falta cambiar el .env ni crear .env.local en el servidor: cada ambiente toma su valor del compose.
(Luego, con la imagen optimizada, en producción pasa a "args" en vez de "environment", ver OPTIMIZANDO IMAGEN)


/---------- OPTIMIZANDO IMAGEN ----------/

Nota: Se crea frontend/Dockerfile.prod con multi-stage build (construcción en varias etapas):
* Paso 1 (build-stage): usa Node para compilar el frontend (npm run build) -> genera /app/dist con HTML, JS y CSS estáticos
* Paso 2: usa Nginx y copia SOLO /app/dist (COPY --from=build-stage). Node, node_modules y el código no quedan en la imagen final -> imagen mucho más liviana

# Paso 1
FROM node:20.5.0-alpine3.18 AS build-stage
WORKDIR /app/
COPY package*.json .
RUN npm install
COPY . .
ARG VITE_API_URL
RUN ["npm", "run", "build"]

# Paso 2
FROM nginx:1.25.1-alpine3.17-slim
COPY --from=build-stage /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

docker build -t holamundoapp -f Dockerfile.prod . --------------- construye la imagen con un Dockerfile distinto (desde la carpeta frontend)
* -f Dockerfile.prod: qué Dockerfile usar (sin -f busca "Dockerfile")
* . (punto final): el contexto, la carpeta desde donde se toman los archivos. Es OBLIGATORIO, sin él da error "requires 1 argument"

docker run -d -p 8080:80 --name holamundoapp holamundoapp -------- para probar la imagen (Nginx escucha en el puerto 80)

En compose.prod.yaml el servicio app queda así:
  app:
    build:
      context: ./frontend
      dockerfile: Dockerfile.prod
      args:
        VITE_API_URL: http://[ip_publica_remota]:3000
    ports:
      - 80:80

docker compose -f compose.prod.yaml up --build ----------------- construye y levanta producción con la imagen optimizada

Ojo:
* VITE_API_URL se fija al CONSTRUIR (npm run build la escribe dentro del JS). Por eso en producción va en "args" y no en "environment" (Nginx no lee variables). Si cambia la IP hay que reconstruir.
* "args" del compose solo llega si el Dockerfile declara "ARG VITE_API_URL" (antes del npm run build), si no se ignora y se usa el .env
* El puerto cambia a 80:80 (Nginx), ya no 80:5173 (Vite)
* El volumen ./frontend/src:/app/src ya no sirve en producción (Nginx no usa /app), se quita
* Escribir "AS" en mayúscula en el FROM, si no Docker muestra un warning (FromAsCasing)



