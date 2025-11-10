```yml
version: '3.8' # Määrittelee käytettävän version
# Määritellään luotavat kontit
services:
  # PostgreSQL-kontin asetukset
  postgresql:
    image: postgres:18-trixie # Peruslevykuva muodosssa nimi:tagi-tagi-tagi
    ports:
      - 5434:5432 # Oikeassa koneessa on jo 5432 portti käytössä annetaan kontin ulosnäkyväksi portiksi 5434
    environment:
      - POSTGRES_PASSWORD=Q2werty7 # Salasanan luominen
    volumes:
      - db:/var/lib/postgresql # Ohjataan postgres-datahakemiston tiedot taltioon db
  # Node-sovelluksen kontin asetukset
  app:
    build: 
      context: . 
      dockerfile: Dockerfile
    env_file: ./.env
    ports:
      - "$APP_USER_PORT:$APP_CONTAINER_PORT"
    depends_on:
      - postgresql
    command: node app.js
volumes: 
  db: # Luodaan db-taltio
```