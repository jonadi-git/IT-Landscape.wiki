# Wiki MongoDB
Welkom bij de documentatie Wiki MongoDB. Hier vind je handleidingen voor installatie, configuratie en gebruik van MongoDB, evenals tips voor probleemoplossing.

***

## Wat is MongoDB?
MongoDB is een toonaangevende NoSQL-database die bekend staat om zijn flexibiliteit, schaalbaarheid en vermogen om te werken met ongestructureerde gegevens. In plaats van de traditionele tabel-gebaseerde structuur van relationele databases, maakt MongoDB gebruik van JSON-achtige BSON-documenten (Binary JSON) met dynamische schema's. Dit biedt ontwikkelaars de vrijheid om gegevens op te slaan zonder vooraf een schema te definiëren, wat bijzonder nuttig is voor toepassingen waar gegevensstructuren kunnen veranderen of evolueren.

Belangrijkste Kenmerken:
* Schema-loos: Flexibele documenten die gemakkelijk kunnen worden aangepast.
* Horizontale schaalbaarheid: Ondersteunt sharding voor schaalverdeling.
* Hoge prestaties: Snelle lees- en schrijfprestaties.
* Rijke query taal: Ondersteunt krachtige query's en aggregaties.

***
## Externe Beheersoftware voor MongoDB

Naast het gebruik van command-line tools zoals `mongo` en `mongosh`, biedt MongoDB ook verschillende externe beheerssoftware voor het beheren van databases:
* `MongoDB Compass`: Dit is de officiële grafische gebruikersinterface (GUI) van MongoDB. Compass stelt gebruikers in staat om databases te verkennen, query's te maken, schema's te analyseren en prestaties te monitoren. Het biedt een gebruiksvriendelijke omgeving voor zowel ontwikkelaars als databasebeheerders.

* `Robo 3T (voorheen Robomongo)`: Een lichtgewicht, gratis MongoDB GUI dat een shell-ervaring biedt met ondersteuning voor query's, documentweergave en bewerking. Het is populair bij ontwikkelaars vanwege de eenvoudige interface en gebruiksgemak.

* `Studio 3T`: Dit is een meer geavanceerde tool met uitgebreide functies voor het beheren van MongoDB-databases, inclusief visuele querybouwers, schema-exploratie en geautomatiseerde taken. Het is gericht op professionele gebruikers die geavanceerde databasebeheerfunctionaliteit nodig hebben.
***
## Backup van MongoDB Databases
Een belangrijk aspect van databasebeheer is het maken van regelmatige backups om gegevensverlies te voorkomen. MongoDB biedt verschillende opties voor het maken van backups:

* `Mongodump en Mongorestore`: `mongodump `is een command-line tool die een dump van je database maakt in BSON-formaat. Deze dump kan later worden hersteld met behulp van `mongorestore`. Dit is handig voor regelmatige backups of het migreren van databases naar een andere server.


```
mongodump --db jouw_database --out /pad/naar/backup

```
Om een backup te herstellen:

```
mongorestore /pad/naar/backup/jouw_database

```

* `Automatische Backups in de Cloud`: Als je MongoDB Atlas gebruikt, de cloud-database service van MongoDB, kun je automatische backups instellen via de Atlas UI. Dit maakt het beheer van backups eenvoudig en betrouwbaar, met de mogelijkheid om naar specifieke punten in de tijd terug te keren.

* `Snapshot Backups:`: Voor on-premise of self-hosted MongoDB-implementaties kunnen snapshots van de gehele database worden gemaakt op bestandssysteemniveau. Dit vereist echter dat je de database in een consistente staat brengt (door bijvoorbeeld het inloggen te pauzeren) voordat je de snapshot maakt.

* `Replica Sets`: Door gebruik te maken van replica sets, kun je ervoor zorgen dat er altijd een up-to-date kopie van je database is op een andere server. Dit biedt een vorm van gegevensredundantie en verhoogt de beschikbaarheid.

Door deze aanpakken te combineren, kunnen gebruikers ervoor zorgen dat hun MongoDB-databases veilig en betrouwbaar worden beheerd, zelfs in de meest veeleisende omgevingen.

***
## Hoe via Docker Compose een MongoDB databank opzetten?
### Stap 1: Maak een project folder aan in je terminal
```
# Maak een directory aan
mkdir mongo-docker
```

```
# Ga naar de directory die je hebt gemaakt
cd mongo-docker
```

```
# Open de foler in VisualStudioCode
code .
```

***

### Stap 2: Maak een bestand aan in VisualStudioCode in de map mongo-docker
<img width="214" alt="image" src="https://github.com/jonadi-git/IT-Landscape/assets/115789318/ea379803-d542-4d04-9123-76efda7aaeb5">

***

### Stap 3: MongoDB configuratie in het 'docker-compose.yml' bestand
open het bestand 'docker-compose.yml' in de map mongo-docker en schrijf volgende commando's:

```
version: '3.8'

services:
  mongo:
    image: mongo:latest
    container_name: mongodb
    restart: unless-stopped
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: password
    ports:
      - 27017:27017
    volumes:
      - ./database-data:/data/db

```

### Uitleg over de configuratie:

* `version: '3.8'`:
Dit geeft de versie van het Docker Compose bestand aan. Versie 3.8 biedt ondersteuning voor een breed scala aan functies en is compatibel met recente Docker Engine versies.

* `services`:
Hier definieer je de verschillende services die deel uitmaken van je applicatie. In dit geval is er slechts één service, genaamd mongo.

* `mongo`:
Dit is de naam van de service. Het definieert de configuratie voor een MongoDB instance.

* `image: mongo:latest`:
Dit specificeert de Docker image die wordt gebruikt om de container te maken. mongo:latest betekent dat de nieuwste versie van de MongoDB image van Docker Hub wordt gebruikt.

* `container_name: mongodb`:
Hiermee geef je een naam aan de container. In dit geval wordt de container mongodb genoemd. Dit maakt het gemakkelijker om de container te identificeren bij het uitvoeren van Docker commando's.

* `restart: unless-stopped`:
Deze instelling bepaalt het herstartbeleid van de container. unless-stopped betekent dat de container automatisch opnieuw wordt gestart als deze crasht of als Docker opnieuw wordt opgestart, tenzij de container expliciet wordt gestopt door de gebruiker.

* `environment`:
Hier definieer je omgevingsvariabelen die worden doorgegeven aan de container.

* `MONGO_INITDB_ROOT_USERNAME: root`: Dit stelt de root gebruikersnaam in voor de MongoDB instance.
* `MONGO_INITDB_ROOT_PASSWORD: password`: Dit stelt het wachtwoord in voor de root gebruiker van de MongoDB instance.
* `ports`:
Dit deel van de configuratie maakt poorten op de host machine beschikbaar voor de container en verbindt ze met poorten binnen de container.

* `27017:27017`: Dit betekent dat poort 27017 op de host machine wordt gekoppeld aan poort 27017 in de container. MongoDB luistert standaard op poort 27017, dus dit maakt het mogelijk om verbinding te maken met MongoDB via localhost:27017 vanaf de host machine.
* `volumes`:
Hier geef je aan welke volumes moeten worden gekoppeld aan de container. Volumes worden gebruikt voor het persistent opslaan van data, zodat data niet verloren gaat wanneer de container wordt gestopt of verwijderd.

* `./database-data:/data/db`: Dit koppelt de database-data directory op de host machine aan de /data/db directory in de container. MongoDB slaat standaard zijn databasebestanden op in /data/db, dus dit zorgt ervoor dat de databasebestanden worden opgeslagen op de host machine in de database-data directory. Hierdoor blijven je gegevens behouden, zelfs als de container opnieuw wordt opgestart of verwijderd.

***
### Stap 4: Run de mongo-docker container
Ga terug naar je terminal en voer volgende commando om de mongo-docker container te runnen:

```
# Docker container laten runnen
docker-compose up -d
```



***
## MongoDB in Visual Studio Code
### Stap 1: Open Visual Studio Code
Open Visual Studio Code 
Daarna ga je naar het extensie icoontje:

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/8b6aa074-bcd3-4bc9-b627-4954ac5eafcd)

***

### Stap 2: Download MongoDB for Vscode
Installeer de extensie

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/89508740-6d55-40a7-93ac-d1f471eb16b4)

Na het installeren van de extensie krijg je een mongoDB icoontje te zien in het activiteitenbalk

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/a25affd4-4754-4006-ad7b-725cf1348ab7)


***

### Stap 3:Verbind met databank
Om met het databank te verbinden klik je op 'add connection'

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/0f39a6ca-4542-4f14-8e0d-468c9e62c93a)

Nu heb je twee opties:
1. Verbinden met een databank dan klik je op 'connect'
2. Wil je een databank aanmaken dan klik je op 'open form'

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/626e4f76-2a46-446e-845c-0bb94d824152)

> **Als je voor de tweede optie hebt gekozen, om een databank aan te maken dan volg je de deze stappen.**
***
## Hoe maak  je een databank aan met 'open form'

1. Eerst klik je op 'open form'

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/626e4f76-2a46-446e-845c-0bb94d824152)

***

2. Daarna klik je op 'Advanced connection options'

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/62726aeb-627c-440a-a09b-9874000c3a98)

***

3. In `General` in de tab `Connection String Scheme` kies je voor `mongodb`

4. In `Host` wordt vervolgens vanaf de host machine localhost:27017 gekoppeld aan de poort 27017 in de container.

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/bf62a182-484f-48de-bf92-d331dbc20c3a)


***
5. Nu ga je naar de tab `Authentication` en in de `Authentication Method` kies je voor `Username/Password`

6. Vul nu de gegevens in die je had gekzen  om het volgende in te vullen:

`Username: root`

`Password: password`

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/64d1ccb7-825e-47a1-b692-11a2ce759318)

7. Tenslotte klik je op `Save & Connect`

***
Na het invullen krijg je onderaan een melding te zien dat je succesvol verbonden bent.

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/96bfeca5-a058-4864-88d5-59079cd79278)

Wanneer je op het mongoDB icoontje klikt in de activiteitenbalk, krijg je je `connections` te zien

![image](https://github.com/jonadi-git/IT-Landscape/assets/115789318/93f0efa0-8581-4927-888c-ba1583627d5c)


***
### Voor hulp bij problemen kun je terecht bij:
* Officiële Docker-documentatie op [docs.docker.com](https://docs.docker.com/)
* Officiële mongodb-documentatie op [mongodb.com](https://www.mongodb.com/docs/)
* A Step-by-Step Guide volgen op Youtube: [MongoDB in Docker](https://www.youtube.com/watch?v=gFjpv-nZO0U)
* [MongoDB on Your Local Machine Using Docker: A Step-by-Step Guide](https://www.nileshblog.tech/mongodb-on-your-local-machine-using-docker/?utm_content=cmp-true)
