FROM node:26.14.0-alpine

COPY package.json package-lock.json ./

RUN NODE_ENV=production npm ci

COPY ./src ./src

CMD npm run start