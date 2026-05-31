# Wat is CI/CD ?

**Continuous Integration**

**Continuous Integration** is een concept dat ervoor zorgt dat ontwikkelaars zich kunnen focussen op het belangrijke werk, namelijk het schrijven van nieuwe kwalitatieve code en zich niet druk hoeven te maken over het integreren van de code in de bestaande systemen.

Het doel van CI is om een duidelijke en geautomatiseerde manier te creëren voor het ontwikkelen, bouwen en testen van applicaties. Binnen grotere organisaties zijn er verschillende teams van verschillende expertises die allemaal werken aan dezelfde applicatie. Met een duidelijk integratieproces is de kans groter dat teams codewijzigingen vaker doorvoeren, wat resulteert in een betere samenwerking tussen verschillende teams en softwarekwaliteit.

**Continuous delivery**

**Continuous delivery** begint waar Continuous Integration stopt. CD vereenvoudigt het proces om de nieuwe codewijzigingen op verschillende omgevingen te krijgen. Dit kan bijvoorbeeld een productieserver zijn. De meeste teams hebben te maken met veel andere omgevingen dan productie, zoals acceptatie- en testomgevingen die elk weer een eigen configuratie hebben. CD zorgt ervoor dat er een geautomatiseerde manier is om codewijzigingen door te voeren naar deze verschillende omgevingen.

# Wat zijn voordelen CI/CD ?

**1 - Snellere time-to-market:**

CI/CD automatiseert het testen en implementeren, waardoor je sneller nieuwe functies en updates kan uitbrengen.

**2 - Betrouwbare software:**

Door geautomatiseerd testen wordt alleen gevalideerde code geïmplementeerd, wat de kans op storingen na release minimaliseert.

**3 - Kostenbesparingen:**

Bugs worden vroeg opgespoord, waardoor dure fixes na release vermeden worden. Automatisering van repetitieve taken vermindert ook de werklast van development teams.

**4 - Snel aanpassingsvermogen:**

CI/CD maakt frequente kleine releases mogelijk, waardoor feedbackloops kort blijven en je snel kan reageren op veranderende marktomstandigheden.

# Instructies

**1 - Clone de repository met deze commando:**

`git clone https://github.com/docker/getting-started-app.git`

<img width="665" height="42" alt="image" src="https://github.com/user-attachments/assets/b0159417-5417-42fa-871c-f013e0ce6a0b" />


**2 - Maak een Dockerfile:**


`FROM node:24-alpine`

`WORKDIR /app`

`COPY . .`

`RUN npm install --omit=dev`

`CMD ["node", "src/index.js"]`

`EXPOSE 3000`


<img width="537" height="242" alt="image" src="https://github.com/user-attachments/assets/e1922f7b-8cc5-4f49-a165-ba3ef477ace6" />

**3 - Bouw de image van je Dockerfile:**

`cd /path/to/getting-started-app`

**en daarna build/bouwen:**

`docker build -t getting-started .`

<img width="707" height="298" alt="image" src="https://github.com/user-attachments/assets/1cced58a-0fda-4495-99c1-bdf315bdab02" />

**4 - Run je container door deze commando te gebruiken:**

`docker run -d -p 127.0.0.1:3000:3000 getting-started`

<img width="607" height="58" alt="image" src="https://github.com/user-attachments/assets/a1d3ea0c-9425-41d9-8d48-06123f0366ac" />

**5 - Push & Commit je code in je Github repository**

`git add .`

`git commit -m "put info here" `

`git push`

**6 - Maak een .yml file**

Je moet meerdere bestand maken met **'.yml'** file daarin.

zoals dit:

<img width="227" height="110" alt="image" src="https://github.com/user-attachments/assets/9bb17cd6-a1f8-47af-b769-4b2e73eac5a1" />

**7 - docker-publish.yml aanmaken**

Kopiëer dit van deze bestand en plak dat in je file:

```yaml
name: Create and publish a Docker image

on:
  push:
    branches: ["main"]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push-image:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v6

      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

      - name: Generate artifact attestation
        uses: actions/attest@v4
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```
Daarna pusht je:

`git add .`

`git commit -m "Add GitHub Actions workflow"`

`git push`

**8 - Je checkt als je Github Action Workflow werkt**

<img width="1000" height="375" alt="image" src="https://github.com/user-attachments/assets/6ee36548-9f8c-4a47-b030-6c423b6eb7f2" />

<img width="1000" height="375" alt="image" src="https://github.com/user-attachments/assets/ac784066-989c-402b-b1f0-0d30b2b68eb5" />


En als het werkt, is het klaar!

# Bronnen:

https://www.elasticweb.nl/kennisbank/continuous-integration-en-continuous-delivery-verder-uitgelegd

https://refleqt.be/nl/inzichten/de-voordelen-van-ci/cd-voor-jouw-software-development

https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images#publishing-images-to-github-packages

https://docs.docker.com/get-started/workshop/02_our_app/

