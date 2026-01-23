FROM node:20-alpine

WORKDIR /app

COPY apps/booking-service/package.json ./
RUN npm install

COPY apps/booking-service ./

EXPOSE 8001

CMD ["npm", "run", "dev"]
