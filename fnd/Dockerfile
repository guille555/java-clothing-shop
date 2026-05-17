FROM denoland/deno:alpine-2.7.14 AS builder

WORKDIR /app

COPY package.json ./

RUN deno install

COPY . .

EXPOSE 3000

CMD [ "deno", "run", "dev" ]
