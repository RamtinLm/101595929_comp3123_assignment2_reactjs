# Backend image: Node.js + Express API
FROM node:24-alpine

WORKDIR /app
ENV NODE_ENV=production

# Install dependencies first (this layer is cached when only code changes)
COPY package*.json ./
RUN npm ci --omit=dev

# Copy the source code (.dockerignore keeps .env, node_modules, logs and uploads out)
COPY . .

# Folders the app writes to, owned by the non-root "node" user
RUN mkdir -p uploads logs && chown -R node:node /app
USER node

EXPOSE 8081
CMD ["node", "server.js"]
