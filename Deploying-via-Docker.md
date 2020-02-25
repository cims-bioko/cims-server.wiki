The following describes how to deploy cims-server using Docker. It does not cover how to setup Docker itself. For that, please refer to the relevant user documentation.

## PostgreSQL Setup

To get started, you need to have access to a PostgreSQL database management server with the PostGIS extension available. Once you have access, you just need to create a database, login role, and schema for the application. The following is how you would do this with psql:

```
create database cims;
\c cims;
create extension postgis;
create extension "uuid-ossp";
create schema cims;
create role cims login;
alter schema cims owner to cims;
alter role cims set search_path='$user',public;
alter role cims password 'whatever-you-want';
\q
```

## Running the Server

Once you have setup the necessary database and user, you can start the application using `docker run`. Below is a sample bash script for running version 4.2 of cims-server, which is automatically downloaded from DockerHub:

```sh
##
# Basic setup
##
VERSION=4.2
DB=db.host.name/openhds
DB_USER=dbuser

##
# Prompt the user for the database password so we don't have to bake it in
##
echo -n "Database password ($DB_USER): " 
read -s DB_PASS
echo

##
# Runs the docker image in production mode
##
docker run \
   -it \
   -v "$HOME/.cims/data:/app-storage/data" \
   -v "$HOME/.cims/forms:/app-storage/forms" \
   -v "$HOME/.cims/logs:/app-storage/logs" \
   -v "$HOME/.cims/submissions:/app-storage/submissions" \
   -p 8080:8080 \
   --net="bridge" \
   -e "SPRING_DATASOURCE_URL=jdbc:postgresql://$DB" \
   -e "SPRING_DATASOURCE_USERNAME=$DB_USER" \
   -e "SPRING_DATASOURCE_PASSWORD=$DB_PASS" \
   -e "LOGGING_PATH=/app-storage/logs" \
   cimsbioko/cims-server:$VERSION
```

This will automatically create the necessary database objects and result in a running server. You can login with the test account (which you should promptly remove or reset the password) username=admin, password=test.