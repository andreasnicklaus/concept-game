FROM node:26.15.1-alpine

COPY package.json package-lock.json ./

RUN NODE_ENV=production npm ci

COPY ./src ./src

CMD npm run start