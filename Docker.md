# Wiki Docker
Welkom bij de Wiki Docker. Deze documentatie biedt een overzicht van Docker, inclusief installatie-instructies, basiscommando's, en belangrijke concepten.

***


## Wat is Docker?
Docker is een platform dat wordt gebruikt voor het ontwikkelen, implementeren en uitvoeren van applicaties in zogenaamde containers. Containers zijn lichtgewicht, draagbare en zelfstandige uitvoerbare eenheden die de applicatie en alle benodigde afhankelijkheden bevatten.

Het wordt gebruikt om de ontwikkeling en implementatie van applicaties te stroomlijnen door ze te isoleren van de omgeving waarin ze worden uitgevoerd, waardoor ze consistent en betrouwbaar kunnen worden uitgevoerd op verschillende systemen.

***


## Wat zijn docker containers?
Docker containers zijn geïsoleerde omgevingen waarin applicaties worden uitgevoerd met hun eigen besturingssysteem, bibliotheken en configuratie. Ze zijn snel te maken, licht van gewicht en delen de onderliggende kernel van het hostbesturingssysteem, waardoor ze efficiënt zijn in gebruik van middelen.

***


## Wat zijn docker images?
Een docker image is een alleen lezen sjabloon met instructies voor het maken van een container. Het bevat alle benodigde bestanden, bibliotheken en configuraties om een container te starten. Images worden gebouwd met behulp van Dockerfiles.


***


## Wat is een dockerfile?
Een Dockerfile is een tekstbestand dat een set instructies bevat waarmee Docker-images kunnen worden gebouwd. Deze instructies worden in chronologische volgorde uitgevoerd om de configuratie van de image te definiëren. Een Dockerfile kan verschillende acties bevatten, zoals het installeren van software, het kopiëren van bestanden naar de image, het instellen van omgevingsvariabelen en het specificeren van het uitvoerbare commando dat moet worden uitgevoerd wanneer een container wordt gestart op basis van de image.
```
# Gebruik een officiële Node.js-runtime als base image
FROM node:18

# Configureer de werkmap binnen de container
WORKDIR /usr/src/app

# Kopieer package.json en package-lock.json naar de werkmap
COPY package*.json ./

# Installeer Node.js dependencies
RUN npm install

# Kopieer de rest van de applicatiecode naar de werkmap
COPY . .

# Open de poort waarop je Express-applicatie luistert
EXPOSE 3000

# Opdracht om de applicatie uit te voeren wanneer de container wordt gestart
CMD ["node", "src/server.js"]
```

Deze Dockerfile definieert de stappen voor het bouwen van een Docker-image voor een Node.js-applicatie. Laten we elke stap eens bekijken:

* `FROM node:18`: Dit definieert het startpunt van onze Docker-image. We gebruiken de officiële Node.js-runtime image met tag 18 als basis. Dit betekent dat onze image zal voortbouwen op een bestaande image van Node.js versie 18.`

* `WORKDIR /usr/src/app`: Dit stelt de werkmap in de container in waar alle volgende opdrachten zullen worden uitgevoerd. In dit geval wordt de werkmap ingesteld op /usr/src/app.`

* `COPY package*.json ./`: Dit kopieert de package.json en package-lock.json bestanden van de host naar de werkmap in de container. Dit is de eerste stap in het bouwproces om de Node.js dependencies te installeren.`

* `RUN npm install`: Deze opdracht wordt uitgevoerd tijdens het bouwproces van de image en installeert de Node.js dependencies die zijn gespecificeerd in de package.json van de applicatie.`

* `COPY . .`: Dit kopieert alle bestanden van de huidige directory (van de host) naar de werkmap in de container. Hiermee worden alle bestanden van de applicatie naar de image gekopieerd.`

* `EXPOSE 3000`: Hiermee wordt poort 3000 opengesteld binnen de container. Dit is de poort waarop de Express-applicatie zal luisteren.`

* `CMD ["node", "src/server.js"]`: Dit stelt de standaardopdracht in die wordt uitgevoerd wanneer de container wordt gestart. In dit geval start het de Node.js-server door het src/server.js-bestand uit te voeren met behulp van Node.js.`

Samengevat bouwt deze Dockerfile een image op basis van Node.js, installeert het de nodige dependencies, kopieert de applicatiecode naar de image, exposeert de juiste poort en definieert de opdracht om de applicatie uit te voeren wanneer de container wordt gestart.

***
## Wat is Docker compose?
Docker Compose is een tool waarmee je eenvoudig meerdere Docker-containers kunt definiëren, configureren en beheren als één enkele applicatie. Het stelt je in staat om de configuratie van deze containers te definiëren in een enkel YAML-bestand genaamd docker-compose.yml. Met Docker Compose kun je snel en efficiënt complexe omgevingen met meerdere services opzetten, zoals een ontwikkelingsomgeving of een productieomgeving.

Hier is een voorbeeld van een eenvoudig docker-compose.yml-bestand. Dit docker-compose.yml-bestand definieert een omgeving met twee services: een applicatieserver (app) en een MongoDB-database (mongodb).
```
version: '3'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - mongodb
    networks:
      - app-network

  mongodb:
    image: mongo
    restart: always
    environment:
      MONGO_INITDB_DATABASE: it-landscape
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```



Laten we de belangrijkste onderdelen van dit bestand bekijken:

* `version: '3'`: Dit geeft de versie van Docker Compose aan die wordt gebruikt in het bestand. In dit geval is het versie 3.

* `services`: Dit is een sectie waarin de verschillende services worden gedefinieerd die je wilt opzetten.

* `app`: Dit definieert de applicatieserver-service. Enkele belangrijke aspecten zijn:

* `build`: .: Dit vertelt Docker Compose om de Dockerfile in de huidige directory te gebruiken om de image voor de applicatieserver te bouwen.
* `ports`: - "3000:3000": Dit koppelt poort 3000 van de host aan poort 3000 van de container, waardoor de applicatie beschikbaar wordt op poort 3000 van de host.
* `depends_on`: - mongodb: Dit geeft aan dat de applicatieserver-service afhankelijk is van de MongoDB-service. Dit betekent dat de MongoDB-service eerst moet worden gestart voordat de applicatieserver wordt gestart.
* `networks`: - app-network: Dit voegt de applicatieserver-service toe aan het aangepaste netwerk genaamd "app-network".
* `mongodb`: Dit definieert de MongoDB-service. Enkele belangrijke aspecten zijn:

* `image: mongo`: Dit geeft aan dat de officiële MongoDB-image moet worden gebruikt voor deze service.
* `restart`: always: Dit zorgt ervoor dat de MongoDB-container altijd opnieuw wordt gestart als deze stopt.
* `environment`: MONGO_INITDB_DATABASE: it-landscape: Dit stelt een omgevingsvariabele in die wordt gebruikt om de naam van de initiële database in MongoDB aan te geven.
* `networks`: - app-network: Dit voegt de MongoDB-service toe aan hetzelfde aangepaste netwerk genaamd "app-network".
* `networks`: Dit definieert aangepaste netwerken die door de services worden gebruikt om met elkaar te communiceren.

* `app-network`: Dit definieert een aangepast brugnetwerk genaamd "app-network", dat wordt gebruikt door zowel de applicatieserver- als de MongoDB-service

Dit docker-compose.yml-bestand  zorgt ervoor dat een applicatieserver en een MongoDB-database worden opgezet als containers, waarbij ze met elkaar kunnen communiceren via het aangepaste netwerk "app-network". De applicatieserver kan worden bereikt op poort 3000 van de host, terwijl de MongoDB-database intern wordt gebruikt door de applicatieserver-service.

***




## Wat is een Docker Hub?
Docker Hub is een gecentraliseerde repository voor het delen en distribueren van Docker-images. Het bevat duizenden openbare images die direct kunnen worden gebruikt, evenals tools voor het bouwen, testen en implementeren van Docker-images. 

![Dockerhub](https://www.javainuse.com/static/dock-8-11-min.JPG)




Door deze concepten te begrijpen en te gebruiken, kunnen ontwikkelaars en operators applicaties snel ontwikkelen, testen en implementeren, terwijl ze profiteren van de flexibiliteit en efficiëntie van containerisatie.

***

## Hoe Docker installeren op Windows, MacOS en Linux?

***

## Windows 
1. Ga naar de officiële Docker-website en download Docker voor Windows: [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Dubbelklik op het gedownloade installatiebestand om het installatieproces te starten.
3. Volg de instructies op het scherm om Docker Desktop te installeren.
4. Nadat de installatie is voltooid, start u Docker Desktop vanuit het menu Start.

**Als er problemen ondervinden volg de stappen op docker officiële documentatie met deze [link](https://docs.docker.com/desktop/install/windows-install/)**

***

## MacOS
1. Ga naar de officiële Docker-website en download Docker Desktop voor Mac: [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Dubbelklik op het gedownloade installatiebestand om het installatieproces te starten.
3. Sleep het Docker-pictogram naar de map Toepassingen om het te installeren.
4. Open Docker Desktop vanuit de map Toepassingen of via Spotlight-zoek.

**Als er problemen ondervinden volg de stappen op docker officiële documentatie met deze [Link](https://docs.docker.com/desktop/install/mac-install/)**

***

## Linux
De installatiestappen kunnen variëren afhankelijk van de Linux-distributie die je gebruikt. Hier zijn algemene stappen voor het installeren van Docker op een Debian/Ubuntu-gebaseerde distributie:

1. Open een terminalvenster.
2. Voer de volgende commando's uit om Docker te installeren:
```
sudo apt-get update

```
```
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

3. Start de Docker-service met het volgende commando:
```
sudo systemctl start docker

```

4. Voeg uw gebruiker toe aan de docker-groep, zodat u Docker-opdrachten zonder sudo kunt uitvoeren:
```
sudo usermod -aG docker $USER

```

5. Log uit en log opnieuw in om de groepsinstellingen toe te passen.

**Als er problemen ondervinden volg de stappen op docker officiële documentatie met deze [Link](https://docs.docker.com/desktop/install/linux-install/)**



***

### Voor hulp bij installatieproblemen kun je terecht bij:

* Officiële Docker-documentatie
* SimpliLearn: [How To Install Docker on Windows? A Step-by-Step Guide](https://www.simplilearn.com/tutorials/docker-tutorial/install-docker-on-windows)
* A Step-by-Step Guide volgen op Youtube voor jouw systeem.
* Zoeken naar oplossingen op sites als Stack Overflow en GitHub.

Als je problemen ondervindt tijdens het installatieproces, raad ik aan om de officiële documentatie te raadplegen en de Docker-communityforums te bezoeken. Deze bronnen bieden uitgebreide hulp en ondersteuning voor verschillende problemen die je zou kunnen tegenkomen tijdens het installeren van Docker op verschillende besturingssystemen.

***

## Basiscommando's voor Docker
Hier is een overzicht van enkele basiscommando's voor Docker, samen met een korte uitleg van hun functie:


```
docker --version

```
**Functie**: Dit commando geeft de geïnstalleerde versie van Docker weer. Handig om te controleren of Docker correct is geïnstalleerd en welke versie er draait.

![docker version](https://github.com/jonadi-git/IT-Landscape/blob/main/docker%20version%20commando.png)

```
docker pull [image-name]

```
**Functie**: Dit commando downloadt een Docker image van een Docker registry.

![docker pull image](https://github.com/jonadi-git/IT-Landscape/blob/main/docker%20pull%20image.png)

```
docker images

```
**Functie**: Dit commando geeft een lijst van alle Docker images die lokaal op je systeem zijn opgeslagen. Je ziet de repository, tag, image ID, en grootte van elke image.

![docker images](https://github.com/jonadi-git/IT-Landscape/blob/main/docker%20images.png)

```
docker run [options] [image-name]

```
**Functie**: Dit commando start een nieuwe container met de gespecificeerde image. 
Bijvoorbeeld: `docker run -it ubuntu`. Dit commando start een interactieve terminal (-it) met de Ubuntu image.

![docker run](https://github.com/jonadi-git/IT-Landscape/blob/main/docker%20run.png)


```
docker ps

```
**Functie**: Dit commando toont een lijst van alle draaiende containers.

![docker ps](https://github.com/jonadi-git/IT-Landscape/blob/main/docker%20ps.png)

```
docker-compose up

```
**Functie**: Start en koppelt de services die zijn gedefinieerd in een docker-compose.yml bestand.

![docker compose up](https://github.com/jonadi-git/IT-Landscape/blob/main/docker-compose%20up.png)

```
docker-compose down

```
**Functie**: Stopt en verwijdert containers en netwerken..

```
docker system prune --volumes -a

```
**Functie**: Deze commando verwijdert ongebruikte containers, netwerken, images en volumes, waardoor je Docker-omgeving wordt opgeschoond en schijfruimte vrijmaakt.

![docker compose down/ docker system prune](https://github.com/jonadi-git/IT-Landscape/blob/main/docker%20down.png)

```
docker-compose up -d

```
**Functie**: Start de services in de achtergrond (-d voor "detached" mode).
![docker compose up -d](https://github.com/jonadi-git/IT-Landscape/blob/main/docker-compose%20up%20-d%20commando.png)


Met deze basiscommando's kun je eenvoudig aan de slag met Docker en containers beheren op je lokale systeem.
***











