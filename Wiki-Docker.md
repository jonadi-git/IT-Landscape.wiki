# Docker

## Wat is docker?
Docker is een platform dat wordt gebruikt voor het ontwikkelen, implementeren en uitvoeren van applicaties in zogenaamde containers. Containers zijn lichtgewicht, draagbare en zelfstandige uitvoerbare eenheden die de applicatie en alle benodigde afhankelijkheden bevatten.

Het wordt gebruikt om de ontwikkeling en implementatie van applicaties te stroomlijnen door ze te isoleren van de omgeving waarin ze worden uitgevoerd, waardoor ze consistent en betrouwbaar kunnen worden uitgevoerd op verschillende systemen.

## Wat zijn containers?
Containers zijn geïsoleerde omgevingen waarin applicaties worden uitgevoerd met hun eigen besturingssysteem, bibliotheken en configuratie. Ze zijn snel te maken, licht van gewicht en delen de onderliggende kernel van het hostbesturingssysteem, waardoor ze efficiënt zijn in gebruik van middelen.

## Wat zijn Images?
Een image is een alleen-lezen sjabloon met instructies voor het maken van een container. Het bevat alle benodigde bestanden, bibliotheken en configuraties om een container te starten. Images worden gebouwd met behulp van Dockerfiles.

## Wat is een Dockerfile?
Een Dockerfile is een tekstbestand met een reeks instructies die Docker vertellen hoe een image moet worden gebouwd. Het bevat commando's zoals het installeren van software, kopiëren van bestanden en instellen van omgevingsvariabelen.

## Wat is een Docker Hub?
Docker Hub is een gecentraliseerde repository voor het delen en distribueren van Docker-images. Het bevat duizenden openbare images die direct kunnen worden gebruikt, evenals tools voor het bouwen, testen en implementeren van Docker-images.

Door deze concepten te begrijpen en te gebruiken, kunnen ontwikkelaars en operators applicaties snel ontwikkelen, testen en implementeren, terwijl ze profiteren van de flexibiliteit en efficiëntie van containerisatie.

## Hoe Docker installeren op Windows, MacOS en Linux?

## Windows 
1. Ga naar de officiële Docker-website en download Docker voor Windows: [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Dubbelklik op het gedownloade installatiebestand om het installatieproces te starten.
3. Volg de instructies op het scherm om Docker Desktop te installeren.
4. Nadat de installatie is voltooid, start u Docker Desktop vanuit het menu Start.

## MacOS
1. Ga naar de officiële Docker-website en download Docker Desktop voor Mac: [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Dubbelklik op het gedownloade installatiebestand om het installatieproces te starten.
3. Sleep het Docker-pictogram naar de map Toepassingen om het te installeren.
4. Open Docker Desktop vanuit de map Toepassingen of via Spotlight-zoek.

## Linux
De installatiestappen kunnen variëren afhankelijk van de Linux-distributie die je gebruikt. Hier zijn algemene stappen voor het installeren van Docker op een Debian/Ubuntu-gebaseerde distributie:

1. Open een terminalvenster.
2. Voer de volgende commando's uit om Docker te installeren:
`sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io`

3. Start de Docker-service met het volgende commando:
`sudo systemctl start docker`

4. Voeg uw gebruiker toe aan de docker-groep, zodat u Docker-opdrachten zonder sudo kunt uitvoeren:
 `sudo usermod -aG docker $USER`

5. Log uit en log opnieuw in om de groepsinstellingen toe te passen.

### Verwijzing naar bronnen waar je hulp kan vinden als er problemen ondervinden bij het installatieproces.
* Officiële Docker-documentatie
* SimpliLearn: [How To Install Docker on Windows? A Step-by-Step Guide](https://www.simplilearn.com/tutorials/docker-tutorial/install-docker-on-windows)
* A Step-by-Step Guide volgen op Youtube voor jouw systeem.
* Zoeken naar oplossingen op sites als Stack Overflow en GitHub.

Als je problemen ondervindt tijdens het installatieproces, raad ik aan om de officiële documentatie te raadplegen en de Docker-communityforums te bezoeken. Deze bronnen bieden uitgebreide hulp en ondersteuning voor verschillende problemen die je zou kunnen tegenkomen tijdens het installeren van Docker op verschillende besturingssystemen.

## Basiscommando's voor Docker
Hier is een overzicht van enkele basiscommando's voor Docker, samen met een korte uitleg van hun functie en hoe ze te gebruiken

### Docker run
Functie: Dit commando wordt gebruikt om een container te maken en te starten op basis van een specifieke Docker-image.
Gebruik: Het basisgebruik van docker run is als volgt:

## Dockerfile
Een Dockerfile is een tekstbestand dat een set instructies bevat waarmee Docker-images kunnen worden gebouwd. Deze instructies worden in chronologische volgorde uitgevoerd om de configuratie van de image te definiëren. Een Dockerfile kan verschillende acties bevatten, zoals het installeren van software, het kopiëren van bestanden naar de image, het instellen van omgevingsvariabelen en het specificeren van het uitvoerbare commando dat moet worden uitgevoerd wanneer een container wordt gestart op basis van de image.



