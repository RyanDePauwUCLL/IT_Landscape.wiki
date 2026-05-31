# Wat is MongoDB ?

**MongoDB** is een **documentgeoriënteerd databaseprogramma** dat op meerdere platforms werkt, waarvan de **sourcecode** beschikbaar is en dat onder de **NoSQL-databases** valt. Het maakt gebruik van **JSON-achtige** documenten met optionele schema's en het wordt ontwikkeld door **MongoDB** Inc.

## Wat zijn de voordelen van een NoSQL database ?

De explosieve groei van **digitale data** heeft bedrijven ertoe aangezet om over te stappen op een modernere aanpak voor **gegevensopslag**. Hier zijn de belangrijkste redenen waarom **ontwikkelaars** kiezen voor **NoSQL-databases**.

**Flexibiliteit**

**NoSQL** vereist geen strikte, vooraf gedefinieerde schema's, waardoor gegevens in een vrijere vorm kunnen worden opgeslagen. Ontwikkelaars kunnen zo sneller applicaties bouwen zonder zich zorgen te maken over datastructuren. Bovendien kunnen **NoSQL-databases** **gestructureerde, semi-gestructureerde en ongestructureerde gegevens** verwerken in één gegevensopslag.

**Schaalbaarheid**

In plaats van extra servers toe te voegen, schalen **NoSQL-databases** horizontaal uit via **standaardhardware**. Dit maakt het mogelijk om meer verkeer op te vangen zonder uitvaltijd, waardoor ze ideaal zijn voor groeiende datasets en applicaties.

**Hoge prestaties**

De **schaalbare** architectuur zorgt voor snelle en voorspelbare responstijden, zelfs wanneer het gegevensvolume toeneemt. Daarom worden NoSQL-databases veel gebruikt in applicaties die dagelijks grote hoeveelheden gegevens verwerken en tegelijk een vlotte gebruikerservaring vereisen.

# Waarom MongoDB? & Praktische toepassingen

**MongoDB** is een flexibele **NoSQL-database** die goed past bij moderne toepassingen waar snelheid, schaalbaarheid en variabele datastructuren een rol spelen. Dankzij het documentgeoriënteerde model, automatische failover en ondersteuning voor complexe queries is het inzetbaar in veel verschillende contexten.

**Moderne webapplicaties**

MongoDB is gebouwd voor hoge lees- en schrijfsnelheden, waardoor het ideaal is voor schaalbare webapplicaties die veel data verwerken en goede prestaties vereisen.

**AI, edge en IoT**

Het flexibele datamodel maakt MongoDB geschikt voor AI-, edge- en IoT-toepassingen, waarbij vaak grote hoeveelheden uiteenlopende data in realtime worden verwerkt.

**Big data**

Voor big data-toepassingen biedt MongoDB snelle data-ingestie, lage latentie, realtime analyse en eenvoudige horizontale schaalbaarheid, allemaal binnen één platform.

**Single view-applicaties**

Met zijn flexibele schema en de mogelijkheid om data uit meerdere bronnen samen te voegen, maakt MongoDB het eenvoudig om één gecombineerd overzicht van je data te creëren.

# Installatie

**1 - Je installeert eerst Docker Desktop via deze link:**

https://www.docker.com/products/docker-desktop/

**2 - Je checkt als Docker geïnstalleerd is:**

`docker --version`

<img width="306" height="44" alt="image" src="https://github.com/user-attachments/assets/0e6891ed-0e51-43c5-94b1-b9b846e2758d" />

**3 - Pull de MongoDB image**

`docker pull mongodb/mongodb-community-server`

<img width="841" height="234" alt="image" src="https://github.com/user-attachments/assets/122e5c0a-6aed-4a82-944b-60503784e296" />

Hiermee downloadt je de officiële MongoDB Community Server-afbeelding (image)

**4 - Maak een Docker Volume (optioneel)**

Om uw MongoDB-gegevens na de levenscyclus van de container te laten voortbestaan

`docker volume create mongodb_data`

<img width="453" height="43" alt="image" src="https://github.com/user-attachments/assets/fc89df4a-98a9-4022-b656-e3ab2524b99a" />

**5 - Uitvoeren MongoDB container**

**Basis run commando:**

`docker run --name mongodb -d -p 27017:27017 mongodb/mongodb-community-server`

**Met datapersistentie met behulp van het volume**

`docker run --name mongodb -d -p 27017:27017 -v mongodb_data:/data/db mongodb/mongodb-community-server`

**Met authenticatie ingeschakeld:**

`docker run --name mongodb -d -p 27017:27017 -v mongodb_data:/data/db -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=password mongodb/mongodb-community-server`

<img width="975" height="52" alt="image" src="https://github.com/user-attachments/assets/c78e8350-f516-43ca-ad23-a26e612aa663" />

**6 - Controleer of MongoDB actief is**

`docker ps`

<img width="1097" height="46" alt="image" src="https://github.com/user-attachments/assets/7da5298a-5e88-4166-872f-1eba9a0994ec" />

<img width="975" height="90" alt="image" src="https://github.com/user-attachments/assets/8ec17e26-3cad-467d-b61f-7059b39df2c9" />



Bronnen:

https://www.ovhcloud.com/nl/learn/what-is-mongodb/

https://www.oracle.com/nl/database/nosql/what-is-nosql/#types-of-nosql-databases