# Docker-sovellukset
**Docker** on kontainerisointi- ja ajoympäristö, joka mahdollistaa sovelluksen joustavan virtulisoinnin. Sovellusta varten luodaan Docker-ohjelmiston avulla Linux-ympäristö, johon asennetaan tarvittavat ohjelmointityökalut ja palvelut. Sovelluskehittäjä luo ohjelmakoodista ja sen riippuvuuksista, kuten kirjastoista ja moduuleista Docker **image**:n. Useimmista ohjelmointiympäristöistä on olemassa valmiit imaget, jotka sovelluskehittäjä voi ladata valmiiksi konfiguroituina paketteina **Docker Hub**-palvelusta. Testausta ja tuotantoa varten imagesta luodaan **kontti (container)**, jolla sovellusta ajetaan. Linux-ymäristöissä Docker toimii usein komentoriviltä. Windows- ja Mac-ympäritöissä käytetään pääasiassa **Docker Desktop**-sovellusta, jossa on graafinen käyttöliittymä sovelluksen toimintojen käyttämiseen. Se on asennettavissa myös Linux-koneisiin. Monimutkaisempien sovellusten luomisessa käytetään usein **Docker Compose**-työkalua, jonka avulla useampia kontteja voidaan hallita ja ohjata samalla kertaa, esim. node-sovellusta ja sen PostgreSQL-tietokantaa.

## Virtualisointi
Jotta virtualisointia voidaan käyttää, sen tuki on oltava päällä fyysisen koneen UEFI- tai BIOS-asetuksissa. Asetus löytyy helpoiten tekemällä kysely hakukoneella tietokoneen mallitietojen ja hakusanan BIOS tai UEFI avulla.

## Asentaminen Windows-koneeseen
Windows-alustalla asennus on järkevintä tehdä ottamalla käyttöön Windows Subsystem for Linux version 2 eli WSL2 ja asentamalla Docker Desktop-ohjelma virtualisoinnin hallintaa varten.

## 