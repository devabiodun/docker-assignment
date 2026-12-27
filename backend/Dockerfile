FROM node:24.14.0-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev

COPY src ./src
# COPY . .

ENV NODE_ENV=production

EXPOSE 8080

USER node

CMD ["node", "src/server.js"]
