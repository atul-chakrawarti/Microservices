FROM node:18-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev
COPY app.js ./
ENV NODE_ENV=production
USER node
EXPOSE 3002
CMD ["node", "app.js"]
