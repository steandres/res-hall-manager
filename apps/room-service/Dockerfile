FROM node:20-alpine

WORKDIR /app

# solo lo mínimo
COPY apps/room-service/package.json ./

RUN npm install

COPY apps/room-service ./

EXPOSE 8000

CMD ["npm", "run", "dev"]
