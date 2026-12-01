# reservations-service — version durcie (TP 3).
# 1. node:24-alpine : Node 20 n'est plus maintenu, ses failles ne sont plus corrigées.
# 2. USER 1000 : l'utilisateur « node » fourni par l'image. UID numérique, pour que Kubernetes
#    puisse vérifier que ce n'est pas root.
FROM node:24-alpine

WORKDIR /app

COPY package.json ./
RUN npm install --omit=dev

COPY src ./src

USER 1000

EXPOSE 3002

CMD ["node", "src/index.js"]
