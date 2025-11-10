# Docker-sovellukset
**Docker** on kontainerisointi- ja ajoympäristö, joka mahdollistaa sovelluksen joustavan virtulisoinnin. Sovellusta varten luodaan Docker-ohjelmiston avulla Linux-ympäristö, johon asennetaan tarvittavat ohjelmointityökalut ja palvelut. Sovelluskehittäjä luo ohjelmakoodista ja sen riippuvuuksista, kuten kirjastoista ja moduuleista Docker **image**:n. Useimmista ohjelmointiympäristöistä on olemassa valmiit imaget, jotka sovelluskehittäjä voi ladata valmiiksi konfiguroituina paketteina **Docker Hub**-palvelusta. Testausta ja tuotantoa varten imagesta luodaan **kontti (container)**, jolla sovellusta ajetaan. Linux-ymäristöissä Docker toimii usein komentoriviltä. Windows- ja Mac-ympäritöissä käytetään pääasiassa **Docker Desktop**-sovellusta, jossa on graafinen käyttöliittymä sovelluksen toimintojen käyttämiseen. Se on asennettavissa myös Linux-koneisiin. Monimutkaisempien sovellusten luomisessa käytetään usein **Docker Compose**-työkalua, jonka avulla useampia kontteja voidaan hallita ja ohjata samalla kertaa, esim. node-sovellusta ja sen PostgreSQL-tietokantaa.

## Virtualisointi
Jotta virtualisointia voidaan käyttää, sen tuki on oltava päällä fyysisen koneen UEFI- tai BIOS-asetuksissa. Asetus löytyy helpoiten tekemällä kysely hakukoneella tietokoneen mallitietojen ja hakusanan BIOS tai UEFI avulla.

## Asentaminen Windows-koneeseen
Windows-alustalla asennus on järkevintä tehdä ottamalla käyttöön Windows Subsystem for Linux version 2 eli WSL2 ja asentamalla Docker Desktop-ohjelma virtualisoinnin hallintaa varten.

## WSL2:n käyttöönotto

Asennus edellyttää seuraavien komentojen suorittamista pääkäyttäjänä PowerShell- istunnossa.

`dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`

Microsoftin ohjeen mukaan tietokone on käynnistettävä uudelleen. sit suoritetaan seuraava komento : 
`dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`

Sit ladataan ja asennetaan **WSL2 Linux kernel**-päivitys. Linkistä. Step 4 löytyy.
https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-2---check-requirements-for-running-wsl-2

Asetetaan WSL2 oletusversioks PowerShell komennolla: 

`wsl --list --online`

Komennon suorittaminen tulostaa listan käytettävissäolevista jakeluista. Varsinainen asennus tehään komennolla : 

`wsl.exe --install -d Debian`

## Docker-Desctop- ohjelman asentaminen

Tarkista versio komennolla:

`wsl --version`

Päivitä WSL komentoriviltä:

`wsl --install`

`wsl --update`

Lataa Docker Desctop paketti [Docks.docker](https://docs.docker.com/desktop/setup/install/windows-install/)sivuilta.

sen jälkeen suorita komento 

`$"Docker Desctop Installer.exe" install`

ja sitte 

`Start-Progress'Docker Desktop Installer.exe' -Wait Install` 

Käynnistä Docker ja hyväksy ehdot. 


