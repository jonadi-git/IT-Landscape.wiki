# Wiki CI/CD 
Welkom bij de Wiki CI/CD. Deze documentatie geeft een overzicht van Continuous Integration (CI) en Continuous Deployment (CD) processen, en hoe deze te implementeren in je project.

***
## Wat is CI?
Continuous Integration (CI) is een softwareontwikkelmethode waarbij ontwikkelaars regelmatig hun code wijzigen en deze wijzigingen automatisch testen. Het doel is om fouten snel te identificeren en de integratie van codewijzigingen te vergemakkelijken.

Voordelen van CI:
* Snellere foutdetectie: Problemen worden vroegtijdig gedetecteerd.
* Betere codekwaliteit: Automatische tests verbeteren de algehele kwaliteit.
* Snellere ontwikkeling: Minder tijd nodig om nieuwe functies toe te voegen.

### CI Tools
Er zijn verschillende tools beschikbaar voor CI, zoals:

* Jenkins: Een populaire open-source automation server.
* Travis CI: Geïntegreerd met GitHub, gemakkelijk te configureren.
* CircleCI: Een andere populaire CI tool, biedt snelle configuratie en integratie.

### CI Workflow voorbeelden
1. Code commit: Ontwikkelaars committeren hun code naar de repository.
2. Automatisch testen: Een CI server detecteert de commit en voert automatisch tests uit.
3. Feedback: Resultaten van de tests worden teruggekoppeld naar de ontwikkelaars.

***

## Wat is CD?
Continuous Deployment (CD) is het proces waarbij codewijzigingen automatisch naar productie worden gebracht, nadat ze zijn getest en gevalideerd. Dit zorgt voor een snellere release cyclus.

### Voordelen van CD
* Snellere time-to-market: Functies worden sneller uitgerold naar gebruikers.
* Betere productkwaliteit: Regelmatige updates zorgen voor een stabieler product.
* Efficiëntie: Minder handmatige stappen, meer automatisering.

### CD Tools
Populaire tools voor CD zijn:

* Jenkins: Kan ook worden gebruikt voor deployment pipelines.
* GitLab CI/CD: Biedt geïntegreerde CI/CD mogelijkheden.
* AWS CodePipeline: Een continuous delivery service van AWS.

### CD Workflow voorbeelden
1. Automatische tests: Na de CI pipeline worden extra tests uitgevoerd.
2. Deployment naar staging: De code wordt naar een staging omgeving gedeployed.
3. Automatische acceptatietests: De code wordt automatisch getest in de staging omgeving.
4. Deployment naar productie: Na goedkeuring wordt de code automatisch naar productie gedeployed.

***

## Hoe Docker image creëren?

### Vereisten

1. Je hebt de nieuwste versie van Docker Desktop geïnstalleerd.
2. Je hebt een Git-client geïnstalleerd.
3. Je hebt een IDE of een teksteditor om bestanden te bewerken. Docker raadt aan om Visual Studio Code te gebruiken.

### Stap 1: Teksteditor
Open een een teksteditor om bestanden te bewerken en kloon de repository getting-started-app met behulp van het volgende commando:

```
git clone https://github.com/docker/getting-started-app.git

```
![git clone](https://github.com/jonadi-git/IT-Landscape/blob/main/git-clone.png)

Bekijk de inhoud van de gekloonde repository. Je zou de volgende bestanden en subdirectory's moeten zien.

### Stap 2: Dockerfile bestand aanmaken
Om de afbeelding te bouwen, moet je een Dockerfile gebruiken. Een Dockerfile is eenvoudigweg een tekstbestand zonder extensie dat een script met instructies bevat. Docker gebruikt dit script om een containerafbeelding te bouwen. In de `getting-started-app` directory, maak je een bestand aan met de naam `Dockerfile`. Je kunt de volgende commando's gebruiken om een Dockerfile te maken, afhankelijk van je besturingssysteem.

1. Navigeer naar de `getting-started-app` directory met de volgende commando:

```
cd getting-started-app

```
![cd getting started](https://github.com/jonadi-git/IT-Landscape/blob/main/cd-getting-started.png)

2. Maak de `Dockerfile` bestand aan met de volgende commande:

```
touch Dockerfile

```
![touch dockerfile](https://github.com/jonadi-git/IT-Landscape/blob/main/touch-dockerfile.png)

**Resultaat**
Een andere mogelijkheid is op de `new file` icoontje te klikken en geef bestand de naam `Dockerfile`.
![resultaat dockerfile](https://github.com/jonadi-git/IT-Landscape/blob/main/resultaat%20dockerfile.png)


### Stap 3: Inhoud Dockerfile

Voeg de volgende inhoud toe aan de Dockerfile met deze commando:

```
# syntax=docker/dockerfile:1

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000

```
![syntax dockerfile](https://github.com/jonadi-git/IT-Landscape/blob/main/syntax-dockerfile.png)

### Stap 4: Image opbouwen 

Bouw de afbeelding met de volgende commando's:

Zorg er in de terminal voor dat je je in de getting-started-app directory bevindt. Vervang /path/to/getting-started-app door het pad naar je getting-started-app directory.

```
docker build -t getting-started .

```

![docker build -t](https://github.com/jonadi-git/IT-Landscape/blob/main/docker-build-getting-started.png)

**Uitleg:** Het `docker build` commando gebruikt de Dockerfile om een nieuwe afbeelding te bouwen. Je hebt misschien gemerkt dat Docker veel "lagen" heeft gedownload. Dit komt omdat je de builder hebt geïnstrueerd dat je wilde beginnen met de `node:18-alpine` afbeelding. Maar omdat je die afbeelding niet op je machine had, moest Docker de afbeelding downloaden.

Nadat Docker de afbeelding had gedownload, hebben de instructies in de Dockerfile je applicatie gekopieerd en `yarn` gebruikt om de afhankelijkheden van je applicatie te installeren. De `CMD` directive specificeert het standaardcommando dat moet worden uitgevoerd wanneer een container wordt gestart vanuit deze afbeelding.

Ten slotte markeert de `-t` vlag je afbeelding. Dit kun je zien als een mens-leesbare naam voor de uiteindelijke afbeelding. Aangezien je de afbeelding getting-started hebt genoemd, kun je naar die afbeelding verwijzen wanneer je een container start.

De `.` aan het einde van het `docker build` commando geeft Docker aan dat het in de huidige directory naar de `Dockerfile` moet zoeken.

### Stap 5: Image opstarten
Nu je een image hebt, kun je de applicatie in een container uitvoeren met het `docker run` commando:

```
docker run -dp 127.0.0.1:3000:3000 getting-started
```

![docker run image](https://github.com/jonadi-git/IT-Landscape/blob/main/docker-run-image.png)

**Uitleg:** Het `docker run` commando wordt gebruikt om een nieuwe container te starten op basis van een specifieke afbeelding. De `-d` flag (afkorting van `--detach`) voert de container op de achtergrond uit. Dit betekent dat Docker je container start en je terugbrengt naar de terminalprompt. Je kunt verifiëren dat een container draait door deze te bekijken in het Docker Dashboard onder "Containers", of door `docker ps` in de terminal uit te voeren.

De `-p` flag (afkorting van `--publish`) maakt een poortkoppeling tussen de host en de container. De `-p` flag neemt een stringwaarde in het formaat `HOST:CONTAINER`, waarbij `HOST` het adres op de host is en `CONTAINER` de poort op de container. Het commando publiceert poort 3000 van de container naar `127.0.0.1:3000 `(`localhost:3000`) op de host. Zonder deze poortkoppeling zou je geen toegang hebben tot de applicatie vanaf de host.

### Eindresultaat
Open je webbrowser en ga naar [http://localhost:3000/](http://localhost:3000/).
![eindresultaat image](https://github.com/jonadi-git/IT-Landscape/blob/main/eindresulaat-image.png)

Voeg een items toe en controleer of het werkt. Je kunt items markeren als voltooid en ze verwijderen.

### CLI
Voer het volgende `docker ps` commando uit in een terminal om je containers te bekijken.

```
docker ps
```
Een output vergelijkbaar met het volgende zou moeten verschijnen.

![docker ps image](https://github.com/jonadi-git/IT-Landscape/blob/main/docker-ps-image.png)


### Samenvatting
In deze sectie heb je de basisprincipes geleerd over het maken van een Dockerfile om een afbeelding te bouwen. Nadat je een afbeelding had gebouwd, startte je een container en zag je de draaiende applicatie.



***
## Hoe Docker Image naar GitHub Package Registry Pushen
In deze handleiding wordt uitgelegd hoe je een Docker-afbeelding automatisch kunt pushen naar de GitHub Package Registry. Volg deze stappen om je Docker-afbeelding te configureren en te publiceren naar GitHub.

### Vereisten

* Een GitHub-account
* Een repository op GitHub
* Docker geïnstalleerd en draaiend op je machine

### Stap 1: Voorbereidingen
Zorg ervoor dat je een Docker-afbeelding hebt gebouwd en dat je deze lokaal kunt uitvoeren. Je kunt dit controleren door de afbeelding te bouwen en een container te starten zoals beschreven in de basisdocumentatie.

### Stap 2: Maak een GitHub Package Registry Token aan
1. Ga naar je GitHub-account en navigeer naar `Settings`.

![github account](https://github.com/jonadi-git/IT-Landscape/blob/main/github%20accoutn.png)

2. In het linkerzijmenu scroll tot beneden en klik op `Developer settings`.

![developer settings](https://github.com/jonadi-git/IT-Landscape/blob/main/developer%20settings.png)

3. Klik op `Personal access tokens` vervolgens op `Fine-grained tokens` en daarna op `Generate token`.

![generate token](https://github.com/jonadi-git/IT-Landscape/blob/main/generate%20new%20token.png)

4. Geef je token een beschrijvende naam, selecteer de vereiste scopes (voor package registries is dit meestal write:packages, read:packages en delete:packages), en klik op Generate token.

![Token naam](https://github.com/jonadi-git/IT-Landscape/blob/main/token%20naam.png)

5. Bewaar het token veilig. Je hebt het later nodig voor authenticatie.

### Stap 3: Configureer je Docker CLI
Voordat je je afbeelding naar de GitHub Package Registry kunt pushen, moet je je Docker CLI configureren om je te authenticeren bij GitHub.

### Stap 1: Open VSCode

Open een teksteditor zoasl Visual Studio Code.
Open een Folder om je projectmap te openen. Dit is de map die je Dockerfile en eventuele andere bestanden bevat.

### Stap 2: Maak een .github Map aan
Klik met de rechtermuisknop op de rootmap van je project en kies `New Folder`.
Noem deze nieuwe map `.github`.

### Stap 3: Maak een workflows Map aan
Klik met de rechtermuisknop op de `.github` map en kies `New Folder`.
Noem deze map `workflows`.

### Stap 4: Maak een Workflow YAML-bestand aan
Klik met de rechtermuisknop op de `workflows` map en kies `New File`.
Noem het bestand bijvoorbeeld `publish-image.yaml`.

**Resultaat**
![bestanden](https://github.com/jonadi-git/IT-Landscape/blob/main/bestanden.png)

### Stap 5: Voeg de Workflow Configuratie toe
Open het `publish-image.yaml` bestand en voeg de volgende YAML-configuratie toe. Het moet er zo uitzien.

![voorbeeld yaml config](https://github.com/jonadi-git/IT-Landscape/blob/main/publish%20yml%20config.png)

Je eigen YAML-configuratie kan je vinden in Github Actions daarna op `Configure` en vervolgens kopier je de code.
![publish yml config](https://github.com/jonadi-git/IT-Landscape/blob/main/actions.png)

**Voorbeeld hoe je `Configure `code eruit moet zien**
```
#
name: Create and publish a Docker image

# Configures this workflow to run every time a change is pushed to the branch called `release`.
on:
  push:
    branches: ['release']

# Defines two custom environment variables for the workflow. These are used for the Container registry domain, and a name for the Docker image that this workflow builds.
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

# There is a single job in this workflow. It's configured to run on the latest available version of Ubuntu.
jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    # Sets the permissions granted to the `GITHUB_TOKEN` for the actions in this job.
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write
      # 
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      # Uses the `docker/login-action` action to log in to the Container registry registry using the account and password that will publish the packages. Once published, the packages are scoped to the account defined here.
      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      # This step uses [docker/metadata-action](https://github.com/docker/metadata-action#about) to extract tags and labels that will be applied to the specified image. The `id` "meta" allows the output of this step to be referenced in a subsequent step. The `images` value provides the base name for the tags and labels.
      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
      # This step uses the `docker/build-push-action` action to build the image, based on your repository's `Dockerfile`. If the build succeeds, it pushes the image to GitHub Packages.
      # It uses the `context` parameter to define the build's context as the set of files located in the specified path. For more information, see "[Usage](https://github.com/docker/build-push-action#usage)" in the README of the `docker/build-push-action` repository.
      # It uses the `tags` and `labels` parameters to tag and label the image with the output from the "meta" step.
      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
      
      # This step generates an artifact attestation for the image, which is an unforgeable statement about where and how it was built. It increases supply chain security for people who consume the image. For more information, see "[AUTOTITLE](/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds)." 
      - name: Generate artifact attestation
        uses: actions/attest-build-provenance@v1
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
      

```

### Stap 6: Commit en Push je Wijzigingen

![git commit publish](https://github.com/jonadi-git/IT-Landscape/blob/main/git%20commit%20publish.png)

1. Open de Source Control in het linker zijbalk in VSCode.
2. Je zou de nieuwe .github/workflows en publish-image.yml bestanden moeten zien als ongecommit.
3. Voer een commit uit met een bericht zoals “Add automated Docker image build and push workflow”
4. Klik op de knop om je wijzigingen naar GitHub te pushen.

***

## Hoe CI/CD integreren in je Project?

1. Repository Configuratie: Zorg ervoor dat je repository goed is ingesteld met de juiste branches en permissies.
2. CI/CD Configuratie: Stel je CI/CD tools in. Voeg een configuratiebestand toe (bijv. .travis.yml voor Travis CI, Jenkinsfile voor Jenkins).
3. Automatische Tests: Schrijf en configureer automatische tests.
4. Deployment Scripts: Schrijf scripts voor het automatisch deployen van je code.

```
language: python

python:
  - "3.8"

install:
  - pip install -r requirements.txt

script:
  - pytest

deploy:
  provider: heroku
  api_key: $HEROKU_API_KEY
  app: your-heroku-app-name
  on:
    repo: your-github-username/your-repository
```

***

