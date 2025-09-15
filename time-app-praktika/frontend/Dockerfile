FROM node:21-alpine

WORKDIR /app

COPY package*.json .

RUN npm i

COPY . .

EXPOSE 8954

CMD [ "npm", "run", "dev" ] 