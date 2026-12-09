
# ETAPA 1: Instalar dependencias
FROM node:24-alpine AS dependencias

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

# ETAPA 2: Crear imagen final
FROM node:24-alpine AS produccion

WORKDIR /app

ENV NODE_ENV=production

COPY --from=dependencias /app/node_modules ./node_modules
COPY package*.json ./
COPY app.js ./

EXPOSE 3001

CMD ["npm", "start"]
