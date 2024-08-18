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

