##
# Running a CIMS server instance via Docker
##
```sh
docker run \
   -d \
   -v "$HOME/.cims:/app-storage" \
   --net="bridge" \
   -p 443:443 \
   -e "SERVER_PORT=443" \
   -e "SERVER_SSL_KEY_STORE=/app-storage/tomcat.keystore" \
   -e "SERVER_SSL_KEY_STORE_PASSWORD=<keystore-pass>" \
   -e "SERVER_SSL_KEYSTORETYPE=PKCS12" \
   -e "SERVER_SSL_KEYALIAS=tomcat" \
   -e "LOGGING_PATTERN_CONSOLE=" \
   -e "LOGGING_PATH=/app-storage/logs" \
   -e "SPRING_PROFILES_ACTIVE=migratedb" \
   -e "SPRING_DATASOURCE_URL=jdbc:postgresql://<database-host>/<database>?currentSchema=<schema>" \
   -e "SPRING_DATASOURCE_USERNAME=<database-user>" \
   -e "SPRING_DATASOURCE_PASSWORD=<database-pass>" \
   cimsbioko/cims-server:3.0-SNAPSHOT
```