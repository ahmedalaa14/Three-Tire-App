FROM node:18-alpine as build

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production && npm cache clean --force

COPY . .

RUN npm run build

FROM node:18-alpine as production

WORKDIR /app

RUN addgroup -S nodejs && adduser -S nodejs -G nodejs

COPY --from=build /app/package*.json ./

USER nodejs

EXPOSE 3500

ENV NODE_ENV=production

CMD ["node", "server.js"]