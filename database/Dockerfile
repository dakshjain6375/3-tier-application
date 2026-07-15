FROM mysql:8.0

ENV MYSQL_ROOT_PASSWORD=root
ENV MYSQL_DATABASE=threetierdb
ENV MYSQL_USER=daksh
ENV MYSQL_PASSWORD=root

COPY init.sql /docker-entrypoint-initdb.d/

EXPOSE 3306