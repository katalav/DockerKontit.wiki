Docker compse on ns. **orkestrointisovellus** (orchestrator), joka luo järjestelmän vaatimat kontit, taltiot ja verkot yml-tiedostoon kirjoitettujen ohjeiden perusteella. YAML on suosittu konfiguraatiotiedostojen rakenteita kuvaa kieli. Se on rakenteeltaan aiemmin asetusten määrittelyssä yleisimmin käytettyä XML-kieltä yksinkertaisempi ja nopeammin kirjoitettavissa. Tagien sijaan käytetään sisennettyjä lohkoja, joiden sisällä määritellään tarvittavat asetukset. Sisennykset tehdään 2 välilyönnillä. Kieli on sisennysten suhteen tarkka samalla tavoin kuin Python. Parametreja lueteltaessa käytetään `-`-merkkiä.

Seuraavassa esimerkissä määritellään varsinainen sovellus ja sen tietokantapalvelin `compose.yml`-tiedostossa:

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