FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN apk add --no-cache libc6-compat \
    && npm install -g @nestjs/cli \
    && npm install

COPY . .

EXPOSE 3000

CMD ["npm", "run", "start:dev"]
