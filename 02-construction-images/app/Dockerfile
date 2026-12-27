FROM node:27.0.0-alpha.0.3.0-alpine3.25
RUN addgroup react && adduser -S -G react react
USER react
WORKDIR /app/
RUN mkdir datos
COPY --chown=react package*.json .
RUN npm install
COPY --chown=react . .
ENV API=https://apiv1.miweb.com
EXPOSE 5173
CMD ["npm", "run", "dev"]