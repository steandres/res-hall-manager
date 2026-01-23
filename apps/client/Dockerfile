FROM node:20-alpine

WORKDIR /app

COPY apps/client/package.json ./
RUN npm install

COPY apps/client ./

EXPOSE 3000

CMD ["npm", "run", "dev"]
