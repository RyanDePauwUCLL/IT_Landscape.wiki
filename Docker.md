# Wat is Docker ?

**Docker** is een **open source platform** dat de manier waarop we **software bouwen, implementeren en beheren** compleet heeft veranderd. Dankzij de **Docker** containertechnologie kunnen ontwikkelaars applicaties verpakken in gestandaardiseerde eenheden, klaar voor eenvoudige implementatie.

Deze containers bevatten alles wat nodig is om een applicatie te laten draaien, van code tot dependencies.

# Wat is een docker container ?

Een **container** is een apart proces op je computer dat volledig is afgeschermd van alle andere processen op de hostcomputer. Deze afscherming maakt gebruik van **kernel-namespaces** en cgroups, functies die al geruime tijd in **Linux** aanwezig zijn. Docker heeft ervoor gezorgd dat deze mogelijkheden toegankelijk en gebruiksvriendelijk zijn geworden.

# Wat is een docker image ?

Wanneer een **container** wordt uitgevoerd, maakt deze gebruik van een geïsoleerd bestandssysteem. Dit aangepaste bestandssysteem wordt geleverd door een containerimage. Aangezien de image het bestandssysteem van de container bevat, moet deze alles bevatten wat nodig is om de applicatie uit te voeren: alle afhankelijkheden, configuraties, scripts, binaire bestanden, enzovoort. De image bevat ook andere configuratie-informatie voor de container, zoals omgevingsvariabelen, een standaardcommando dat moet worden uitgevoerd en andere metagegevens.

# Historische context

**Docker** werd ontwikkeld door **Solomon Hykes** als intern project bij **dotCloud**, een Frans bedrijf gespecialiseerd in Platform-as-a-Service. Samen met collega's **Andrea Luzzardi** en **Francois-Xavier Bourlet** bouwde hij Docker voort op de bestaande open source technologieën van **dotCloud**.

In **maart 2013** werd **Docker** uitgebracht als open source project en groeide het snel uit tot de meest gebruikte containerisatie-engine ter wereld.

Een groot voordeel van **Docker** is dat elke container opgeslagen kan worden als een image, lokaal of op **Docker Hub**, een publieke bibliotheek met duizenden kant-en-klare images.

In **2019** werd versie 3 aangekondigd op **DockerCon**. Later dat jaar verkocht **Docker** zijn zakelijk product **Docker Enterprise** aan **Mirantis**, en haalde het bedrijf 35 miljoen dollar op via een investeringsronde.

# Installatie-Instructies

1. Je installeert eerst Docker Desktop via deze link:

* https://www.docker.com/products/docker-desktop/

2. Na installatie open je Docker Desktop
3. Voer het volgende commando uit in je Terminal:

   `wsl --update`
4. Dan voer je deze commando uit om een Docker Desktop tutorial te starten:

   `docker run -dp 80:80 docker/getting-started`

*    `-d` - de container in de achtergrondmodus uitvoeren (op de achtergrond)
*    `-p 80:80` - koppel poort 80 van de host aan poort 80 in de container
*    `docker/getting-started` - de afbeelding die moet worden gebruikt

<div align="center">
  <img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/3b5a5051-1fd4-43c1-8a62-cad9fa59502a" />
</div>

5. Klik op de blauwe 80:80 link in de Port(s) kolom om de tutorial in je browser te openen:
<div align="center">
  <img width="700" height="450" alt="image" src="https://github.com/user-attachments/assets/8f4e2517-10d7-4ace-924e-6baaa84d87a5" />
</div>

6. Je ziet nu de officiële Docker Getting Started tutorial. Volg deze om meer te leren over containers.
<div align="center">
  <img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/c1a85a8e-6e2b-46ca-848a-2d5c1d5255a7" />
</div>

***

# Basiscommando's

Een docker volume is een manier om data buiten de container op te slaan, zodat die data niet verloren gaat als de container stopt of verwijderd wordt.

* `docker volume create <name-of-your-volume>`

<img width="450" height="48" alt="image" src="https://github.com/user-attachments/assets/5302b3b7-8866-47c2-bc43-068720f972f6" />

Daarna ga je de volume runnen met deze commando:

* `docker run -v <name-of-your-volume>:/app/data <name-of-your-app>`

<img width="881" height="463" alt="image" src="https://github.com/user-attachments/assets/7f91487f-753f-49f5-9ab6-08ed1c74e059" />

**Het probleem zonder volumes:**

Alles wat je in een container opslaat, verdwijnt zodra de container wordt verwijderd.

**Wanneer gebruik je het?**

* Database data (MySQL, PostgreSQL)
* Configuratiebestanden die je wilt bewaren
* Bestanden delen tussen meerdere containers

**Andere handige docker volume commando's:**

* `docker volume ls` - Alle volumes bekijken in een lijst door `ls`
* `docker volume inspect <ur-volume>` - details van een volume
* `docker volume rm <ur-volume>`- Volume verwijderen

***

Deze commando toont de laatste version van je Docker:

* `docker --version`

<img width="366" height="49" alt="image" src="https://github.com/user-attachments/assets/df34d922-c649-4f69-bc50-952580fe3129" />

***

Deze commando downloadt een Docker image van een registry (standaard Docker Hub) naar je lokale machine:

* `docker pull <image>`

Vb.

<img width="889" height="358" alt="image" src="https://github.com/user-attachments/assets/815e2609-6636-492e-a027-eef117012d7d" />

Deze commando toont alle images die je lokaal hebt staan:

* `docker images`

<img width="1096" height="102" alt="image" src="https://github.com/user-attachments/assets/0555ccd3-2803-46fe-8d73-5a3069538850" />

**Het kan ook in een list:**

* `docker image ls`

Deze commando verwijdert een of meer images van je systeem:

* `docker image rm <options> image <image...>` - Je kan ook een optie toevoegen `-f` gebruiken deze verwijdert de image zelfs als een container deze nog gebruikt.

***

Deze commando toont een lijst van alle actief draaiende containers op je machine:

* `docker ps`

<img width="1219" height="59" alt="image" src="https://github.com/user-attachments/assets/0c3b245d-ac2c-44ea-8102-7e10b06c2de4" />

***

Deze commando stuurt een signaal naar de container om netjes af te sluiten:

* `docker stop <the-container-id>`

<img width="390" height="41" alt="image" src="https://github.com/user-attachments/assets/4660b23b-89e6-4150-bde1-f570d4b2d8b4" />

***

Deze commando verwijdert een gestopte container:

* `docker rm <the-container-id>`

* `docker rm -f <the-container-id>` - De `-f` dwingt het Docker om de container eerst te stoppen en daarna meteen te verwijderen, in één stap.

<div align="center">
<img width="1004" height="390" alt="image" src="https://github.com/user-attachments/assets/8f6a3e05-0f7d-491c-8363-db939f4997db" />
</div>

***

Deze commando stopt en herstart een of meer containers:

* `docker restart <options> <container>`

**Opties:**

* `docker restart -t 10 <container>`
* `docker restart -s SIGTERM 10 <container>`

***

Deze commando toont alle netwerken die bekend zijn bij de Docker Engine:

* `docker network ls <options>`

**Opties:**

* `docker network ls -q` - Toont alleen de network ID's
* `docker network ls --filter driver=bridge` - Filtert op driver type
* `docker network ls --no-trunc` - Toont de volledige ID's van de network bv. **a1b2c3d4e5f6**

<img width="977" height="477" alt="image" src="https://github.com/user-attachments/assets/881546e9-04cb-4af9-8b22-1d4cfd694e43" />

Als je nog geen netwerk hebt, kun je er een aanmaken met het volgende commando:

* `docker network create <network-name>`

<img width="630" height="56" alt="image" src="https://github.com/user-attachments/assets/018280f6-64bc-4c7e-af0e-78e016b2be29" />

***

# Wat is een Docker File ?

Een **Dockerfile** is simpelweg een tekstbestand met instructies dat wordt gebruikt om een containerimage te maken.

Voorbeeld van een **Dockerfile**:

<div align="center">
   <img width="658" height="121" alt="image" src="https://github.com/user-attachments/assets/5902960e-62c0-4ec0-845c-fd66aebc8f84" />
</div>


1. `FROM node:18-alpine` - Hiermee definieert u een basis voor uw afbeelding.

1. `WORKDIR /app` - Stelt de werkdirectory in voor alle `RUN`, `CMD`, `ENTRYPOINT`, `COPY` en `ADD` instructies die hierop volgen in het Dockerfile.

1. `COPY . .` - Kopieert nieuwe bestanden of mappen uit `<src>` en voegt deze toe aan het bestandssysteem van de container op het pad `<dest>`.

1. `RUN yarn install --production` - Voert alle opdrachten uit in een nieuwe laag bovenop de huidige afbeelding en slaat het resultaat op. `RUN` beschikt ook over een shell-variant voor het uitvoeren van opdrachten.

1. `CMD ["node", "src/index.js"]` - Hiermee kun je het standaardprogramma instellen dat wordt uitgevoerd zodra je de container op basis van deze image start. Elk Dockerfile bevat slechts één `CMD`, en als er meerdere CMD’s zijn, wordt alleen de laatste CMD-instelling meegenomen.

***

6. Als je een Dockerfile hebt, kun je er een `docker image` van bouwen door het volgende commando in je terminal uit te voeren:

`docker build -t getting-started .` -  Deze commando bouwt nu de containerimage.
* `docker build` - het eigenlijke build-commando dat Docker opdracht geeft een image te bouwen vanuit een Dockerfile.
* `-t getting-started` - de -t flag staat voor tag. Dit geeft de image een naam (getting-started)
* `.` - de build context. De punt betekent "gebruik de huidige map". Docker stuurt alle bestanden in die map naar de build-engine, en zoekt daar ook de Dockerfile. Je kunt ook een ander pad opgeven, zoals ../myapp of /home/user/project.

***

# Wat is een Docker Compose ?

**Docker Compose** is een tool waarmee je eenvoudig multi-container Docker-applicaties kunt definiëren en beheren met behulp van een **YAML-configuratiebestand**. Met Docker Compose kun je de verschillende **services, netwerkinstellingen, volumes en andere configuratie-opties** van je applicatie specificeren, waardoor het gemakkelijker wordt om complexe applicatiestacks te bouwen en te implementeren.

# Waarvoor is Docker Compose gebruikt ?

**Docker Compose** maakt het gemakkelijk om de configuratie van je applicatie te definiëren en te beheren met behulp van een eenvoudige **YAML-syntax**. Voor lokale ontwikkeling is **Docker Compose** ook heel sterk: het maakt het gemakkelijk om je applicatie lokaal te ontwikkelen en te testen door alle benodigde services in containers uit te voeren. Docker Compose maakt het ook gemakkelijk om je applicatie te implementeren op elke Docker-compatibele omgeving, of het nu gaat om **lokale ontwikkelmachines, staging- of test-omgevingen of productieclusters**.

## **Voorbeeld van een docker-compose.yml:**

[GeeksForGeeks](https://www.geeksforgeeks.org/devops/docker-compose/)

<img width="582" height="766" alt="image" src="https://github.com/user-attachments/assets/9ec99dda-75ae-4e73-bee3-981c1321b4ee" />

* `version: '3.8'` - Geeft aan welke versie van Docker Compose syntax gebruikt wordt

## **Services**

**Service 1: Web**

<img width="417" height="272" alt="image" src="https://github.com/user-attachments/assets/1142f3b1-2aaf-474d-88f5-7e11e9b7f5b8" />

* `web:`
    `image: nginx:latest` - Gebruikt de officiële **Nginx webserver image**, altijd de nieuwste versie.
* `ports: - "80:80"` - Koppelt met de poort **80 van je computer aan poort** 80 van de container. Je kan de website bereiken via **"localhost:8080"**
* `networks: - frontend` - Verbindt deze container met het frontend netwerk zodat het kan **communiceren** met de **app container**.
* `volumes:`
    `- shared-volume:/usr/share/nginx/html` - **Koppelt het gedeeld **volume aan de map waar **Nginx** zijn bestanden verwacht. Zo kan de app container bestanden aanleveren die **Nginx** dan serveert.
* `depends_on:`
    `- app` - De **web container** wacht tot de app container opgestart is.

***

**Service 2: app (Backend)**

<img width="448" height="210" alt="image" src="https://github.com/user-attachments/assets/dc17746e-4703-4b15-ade4-d4349391cf77" />

* `app:`
  `image: node:14` - Gebruikt de officiële **Node.js** image versie 14.
* `working_dir: /app` - Stelt de werkmap in op **/app**. Alle commando's worden vanuit deze map uitgevoerd.
* `command: node server.js` - Voert dit commando uit wanneer de container opstart, namelijk de **Node.js** server starten.
* `networks:`
    `- frontend` - Verbindt ook deze container met het frontend netwerk zodat web en app met elkaar kunnen praten.
* `volumes:`
    `- shared-volume:/app/data` - Koppelt hetzelfde gedeeld volume aan **/app/data**. Bestanden die hier aangemaakt worden, zijn ook zichtbaar voor de web container.
* `networks:`
  `frontend:`
    `driver: bridge` - Maakt een **netwerk aan met de naam frontend**. Het type **bridge** is het **standaard netwerk** voor **lokale communicatie tussen containers.** Beide containers zitten op dit netwerk en kunnen elkaar bereiken via hun servicenaam
* `volumes:`
  `shared-volume:` - Maakt een **gedeeld volume** aan dat door beide containers gebruikt wordt. Bestanden die app **wegschrijft** naar **/app/data** zijn beschikbaar voor **web via /usr/share/nginx/html** en omgekeerd.

**Service 3: Database (Als je een Database hebt)**

<img width="658" height="184" alt="image" src="https://github.com/user-attachments/assets/3c07c1dd-d60a-46e1-bbae-2308b7f343bf" />

* `environment:`
  `- POSTGRES_USER=user`
  `- POSTGRES_PASSWORD=pass` - Via environment geef je die informatie mee bij het opstarten van de container, anders kun je niet verbinden met de database.

Voeg ook een `.env` aan je `.gitignore`
*`.env`

## Belangrijkste Docker Compose commando's

* `docker compose up` - Start **alle services uit docker-compose.yml**. **Maakt containers, netwerken en volumes** aan als ze nog niet bestaan. Voeg `-d` toe om op de achtergrond te draaien.
* `docker compose down` - **Stopt en verwijdert alle containers en netwerken**.
* `docker compose ps` - **Toont** alle **containers van de applicatie** met hun **status**.
* `docker compose logs` - Toont **logs** van de **services**. Voeg de servicenaam toe om te **filteren**.
* `docker compose exec` - Voert een commando uit binnen een **draaiende container**.
* `docker compose build` - **Bouwt images** opnieuw op na wijzigingen in de **Dockerfile**.
* `docker compose pull` - Downloadt de nieuwste images van **Docker Hub**.
* `docker compose start` - Herstart gestopte **containers** zonder ze opnieuw aan te maken.
* `docker compose stop` - Stopt containers maar **bewaart** ze. Later opnieuw starten met `docker compose start`.
* `docker compose config` - **Valideert** en toont de **configuratie** van **docker-compose.yml**.
