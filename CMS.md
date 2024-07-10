# Wiki CMS
Welkom bij de Wiki CMS. Deze documentatie biedt een overzicht van CMS, biedt ontwikkelaars, gebruikers en bijdragers uitgebreide informatie over het opzetten, gebruiken en bijdragen aan ons CMS, inclusief installatie-instructies, configuratiehandleidingen, en functiebeschrijvingen.

***

## Gekozen CMS?
Ik heb WordPress gekozen als CMS. WordPress is een van de meest populaire content management systemen ter wereld en wordt gebruikt door miljoenen websites. Heb voor WordPress gekozen omdat het wordt geprezen om zijn gebruiksvriendelijkheid, flexibiliteit en uitgebreide gemeenschapsondersteuning.

## Wat is WordPress?
WordPress is gebaseerd op PHP, een populaire server-side programmeertaal, en maakt gebruik van een MySQL-database om inhoud op te slaan. Het is een open-sourceplatform, wat betekent dat de broncode vrij beschikbaar is voor iedereen om te gebruiken, aan te passen en te distribueren, wat heeft bijgedragen aan zijn populariteit en de enorme hoeveelheid beschikbare plugins en thema's.

Belangrijke concepten binnen WordPress zijn:

* Themes (thema's): Deze bepalen het uiterlijk en de vormgeving van een WordPress-website. Er zijn duizenden gratis en premium thema's beschikbaar, variërend van eenvoudige blogs tot geavanceerde zakelijke websites.

* Plugins: Plugins breiden de functionaliteit van WordPress uit. Er zijn plugins beschikbaar voor bijna elke denkbare functie, van SEO-optimalisatie tot e-commerce en beveiliging.

* Editor: WordPress heeft een intuïtieve editor waarmee gebruikers inhoud kunnen maken en bewerken met behulp van een visuele interface, vergelijkbaar met een tekstverwerker. Het biedt ook de mogelijkheid om rechtstreeks in HTML te werken voor meer geavanceerde bewerkingen.

* Widgets en zijbalken: Widgets zijn kleine blokken inhoud die gebruikers kunnen toevoegen aan zijbalken, voetteksten en andere widgetgebieden van hun WordPress-thema. Ze kunnen worden gebruikt voor zaken als recente berichten, kalenders, sociale media feeds en meer.

## Opstart Intructies voor Wordpress via Docker

Hier zijn stapsgewijze instructies voor het opstarten van WordPress via Docker:

### Stap 1: Installeer Docker
Als je Docker nog niet hebt geïnstalleerd, kun je de installatie-instructies vinden op de officiële Docker-website: Docker Installatiehandleiding.

### Stap 2: Maak een nieuw projectmap

```
# Maak een directory aan
mkdir wordpress
```

```
# Ga naar de directory die je hebt gemaakt
cd wordpress
```

```
# Open de map in VisualStudioCode
code .
```


### Stap 3: Maak een docker-compose.yml bestand
Maak een bestand genaamd docker-compose.yml in je projectmap in visual studio code en voeg de volgende inhoud toe:

```
version: "3.8"

services:

  database:
    image: mariadb:10.6.4-focal
    restart: unless-stopped
    ports:
      - 3306:3306
    env_file: .env
    environment:
      MYSQL_ROOT_PASSWORD: '${MYSQL_ROOT_PASSWORD}'
      MYSQL_DATABASE: '${MYSQL_DATABASE}'
      MYSQL_USER: '${MYSQL_USER}'
      MYSQL_PASSWORD: '${MYSQL_PASSWORD}'
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - wordpress-network
    deploy:
      resources:
        limits:
          memory: 2048m

  phpmyadmin:
    depends_on:
      - database
    image: phpmyadmin/phpmyadmin
    restart: unless-stopped
    ports:
      - 8081:80
    env_file: .env
    environment:
      PMA_HOST: database
      MYSQL_ROOT_PASSWORD: '${MYSQL_ROOT_PASSWORD}'
    networks:
      - wordpress-network

  wordpress:
    depends_on:
      - database
    image: wordpress:6.2.2-apache
    restart: unless-stopped
    ports:
      - 8080:80
    env_file: .env
    environment:
      WORDPRESS_DB_HOST: database:3306 # use the same name as database service
      WORDPRESS_DB_NAME: '${MYSQL_DATABASE}'
      WORDPRESS_DB_USER: '${MYSQL_USER}'
      WORDPRESS_DB_PASSWORD: '${MYSQL_PASSWORD}'
    volumes:
      - ./wp-content:/var/www/html/wp-content
    networks:
      - wordpress-network

volumes:
  db-data:

networks:
  wordpress-network:
    driver: bridge  
```

Dit docker-compose-bestand zal een MySQL-container en een WordPress-container opzetten en ze aan elkaar koppelen.

### Stap 4: Maak een .env bestand aan
Maak een bestand genaamd .env in je projectmap in visual studio code en voeg de volgende inhoud toe:

```
MYSQL_DATABASE=wordpress
MYSQL_USER=wp_user
MYSQL_PASSWORD=wp_password
MYSQL_ROOT_PASSWORD=root_password
```



### Stap 4: Start de containers
Navigeer in je terminal naar de projectmap waar je docker-compose.yml zich bevindt.
Voer het commando uit om de containers in de achtergrond te starten.

```
docker-compose up
```

### Stap 5: Toegang tot WordPress
Ga naar je webbrowser en navigeer naar http://localhost:8000 om de WordPress-installatiepagina te openen.
Volg de instructies op het scherm om WordPress te configureren.

***


### Problemen bij het opstarten van WordPress?
Als je problemen ondervindt tijdens het opstartproces, zijn hier enkele bronnen waar je hulp kunt vinden:

* Officiële Docker-documentatie
* WordPress Docker Hub-pagina
* [Stack Overflow](https://stackoverflow.com/) - Een community van ontwikkelaars waar je vragen kunt stellen en antwoorden kunt vinden over allerlei technische problemen.
* [Easy Local WordPress Setup in 5 Minutes with Docker!](https://www.youtube.com/watch?v=gEceSAJI_3s) - stapsgewijze video voor het opstarten van WordPress via Docker

Met deze bronnen en de bovenstaande instructies zou je WordPress moeten kunnen opstarten via Docker zonder al te veel problemen.