FROM node:20-alpine

WORKDIR /app

COPY apps/payment-service/package.json ./
RUN npm install

COPY apps/payment-service ./

EXPOSE 8002

CMD ["npm", "run", "dev"]
