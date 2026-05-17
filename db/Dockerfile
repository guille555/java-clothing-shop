FROM postgres:18-alpine

ENV POSTGRES_DB=java_clothing_shop_db
ENV POSTGRES_USER=admin
ENV POSTGRES_PASSWORD=adminer

COPY init.sql /docker-entrypoint-initdb.d/

EXPOSE 5432
