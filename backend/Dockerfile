FROM node:18-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev && npm cache clean --force

FROM node:18-alpine AS production

WORKDIR /app

RUN addgroup -S nodejs && adduser -S nodejs -G nodejs

ENV NODE_ENV=production

COPY --from=dependencies --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs package*.json ./
COPY --chown=nodejs:nodejs server.js ./

USER nodejs

EXPOSE 3500

CMD ["node", "server.js"]
