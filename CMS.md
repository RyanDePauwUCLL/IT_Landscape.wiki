# Inleiding

## Wat is Drupal ?

**Drupal** is een **open source** Content Management Systeem, ook wel **CMS** genoemd. Het feit dat het een **open source** CMS is, betekent simpelweg dat de code van **Drupal** openbaar is. Iedere programmeur op de gehele wereld kan aan de code werken. Dit betekent simpelweg dat iedere programmeur Drupal kan verbeteren en uitbreiden. Ook is Drupal een Content Management Framework, ook wel **CMF** genoemd

## Waarom heb ik Drupal gekozen ?

Ik heb gekozen voor **Drupal** omdat het is een **veilig en betrouwbaar** **CMS** waarmee je gemakkelijk **verschillende content-types kan beheren zoals blogs, cases en video's.** Het is ook **open-source**, wat betekent dat een grote gemeenschap van ontwikkelaars bijdraagt aan de verbetering en beveiliging van het platform. Daarnaast scoort Drupal goed op **SEO-vriendelijkheid**, wat interessant is voor het genereren van **potentiële leads**.

## Belangrijkste concepten van Drupal:

## Editors

De **Drupal-editor** is typisch een WYSIWYG-interface ("what you see is what you get"), waarmee contentmakers tekst kunnen opmaken, media kunnen invoegen en links kunnen aanmaken zonder HTML te hoeven schrijven.

### **Inhoudstypen**

Inhoudstypen zijn sjablonen voor verschillende soorten inhoud op een Drupal-site, zoals artikelen, blogposts, producten of evenementen. Elk inhoudstype definieert een reeks velden die de structuur en elementen van die inhoud vertegenwoordigen, zoals titels, hoofdtekst, afbeeldingen en datums.

### **Velden**

Velden zijn de bouwstenen van inhoudstypen en maken het mogelijk specifieke stukken informatie op te slaan binnen een inhoudsitem. Drupal biedt een breed scala aan veldtypen, waaronder tekst (zowel plain als opgemaakt), cijfers, datums, afbeeldingen, bestanden en verwijzingen naar andere inhoud of bestanden. Velden kunnen worden aangepast en hergebruikt voor verschillende inhoudstypen.

### **Taxonomie**

Het taxonomiesysteem maakt de categorisering en organisatie van inhoud mogelijk door middel van vocabulaires en termen. Vocabulaires zijn sets gerelateerde termen (zoals categorieën of tags) die kunnen worden toegepast op inhoudsitems, waardoor de organisatie, filtering en zoekfunctie ervan wordt vergemakkelijkt.

### **Views**

Views is een krachtige querybouwer en displaymanager in Drupal waarmee gebruikers aangepaste lijsten en weergaven van inhoud kunnen maken op basis van verschillende criteria. Het maakt het mogelijk dynamische pagina's, blokken en feeds te maken die inhoud weergeven volgens specifieke filters, zoals recente berichten, inhoud per auteur of items getagd met een bepaalde term.

### **Blokken**

Blokken zijn afzonderlijke stukjes inhoud of functionaliteit die in verschillende regio's (zoals headers, voetteksten en zijbalken) op een Drupal-site kunnen worden geplaatst. Dit systeem zorgt voor een hoge mate van flexibiliteit bij het indelen van inhoud en functies op een site.

### **Menu's**

Het menusysteem van Drupal helpt bij het creëren van navigatiestructuren waarmee gebruikers informatie op een site kunnen vinden. Menu's kunnen dynamisch worden gegenereerd op basis van de inhoudsstructuur of handmatig worden samengesteld, waardoor een veelzijdige manier wordt geboden om bezoekers te begeleiden.

### **Modules en thema's**

Modules en thema's beïnvloeden de inhoudsarchitectuur van Drupal aanzienlijk: modules breiden de functionaliteit uit en kunnen nieuwe inhoudstypen, velden of taxonomiesystemen toevoegen, terwijl thema's het uiterlijk en de lay-out van de site bepalen en van invloed zijn op de manier waarop inhoud wordt gepresenteerd.

***

## Achterliggende programmeertaal

**Drupal** is gebaseerd op de **LAMP-stack: Linux (besturingssysteem), Apache (webserver), MySQL (database) en PHP (programmeertaal).** Het heeft een **modulaire opbouw**: functies toevoegen of verwijderen kan door modules te installeren of te deïnstalleren, en het uiterlijk aanpassen doe je via thema's.

***

## Populairste websites die Drupal gebruiken

**Tesla**

**Tesla** is wereldwijd bekend om zijn elektrische voertuigen en groene energieoplossingen. De website fungeert als een bedrijfskritisch platform voor productweergave, software-updates en e-commerce.

**Drupal** stelt **Tesla** in staat om productlanceringen met hoog verkeer soepel te beheren, rijke multimedia-ervaringen te bieden en naadloos te schalen over regio's en talen. De integratie met Tesla's back-endsystemen verbindt marketing, verkoop en klantervaring tot één geheel.

**UNESCO**

**UNESCO** beheert tientallen websites vanuit één **Drupal**-platform via een multisite-architectuur. **UNESCO** beheert tientallen websites vanuit één Drupal-platform via een multisite-architectuur. Dit zorgt voor consistente branding, eenvoudiger onderhoud en meertalige mogelijkheden, terwijl individuele agentschappen hun eigen inhoud kunnen beheren. Sinds november 2021 maakt unesco.org gebruik van herbruikbare contentsjablonen op wereldwijde schaal.

**UNICEF**

**UNICEF** is actief in meer dan 190 landen en gebruikt **Drupal** als **primair CMS** voor het beheren van zijn uitgebreide webplatform. Drupal's multisite-mogelijkheden zorgen voor gestandaardiseerde contentcreatie, uniforme branding en betere toegankelijkheid over alle landenkantoren heen.

**Twee concrete implementaties:**

- **Knowledge Management Platform** – verbindt interne SharePoint-repository's via Drupal, waardoor documenten en media doorzoekbaar en toegankelijk zijn voor mondiale partners, zonder dubbel werk.

- **VentureFund** – herbouwd op Drupal 9 als portaal voor beleggingsprofielen en casestudies, met eenvoudig contentbeheer en een schaalbaar platform voor innovatieve startups.

***

# Opstart-instructies

1 - **Docker Desktop installeren** 

Zorg dat **Docker Desktop** geïnstalleerd is op je computer. Je kan het downloaden via https://www.docker.com/products/docker-desktop

2 - **Open een Terminal**

Command Prompt of Powershell

3 - **Download en start Drupal**

Voer dit commando uit in je **terminal**:

`docker run --name some-drupal -p 8080:80 -d drupal`

<img width="599" height="34" alt="image" src="https://github.com/user-attachments/assets/4bf2608e-b7b2-45b5-a647-9ab592b7227c" />

4 - **Open Drupal in je browser**

Ga naar http://localhost:8080/ in je browser. Je ziet nu de Drupal installatiewizard

<img width="750" height="400" alt="image" src="https://github.com/user-attachments/assets/98e7a103-b10d-4fae-9956-2f290c14b554" />

5 - **Kies een taal**

Selecteer je gewenste taal en klik op **"Save and continue"**

<img width="750" height="400" alt="image" src="https://github.com/user-attachments/assets/a72192c8-67c7-46d7-9f42-01831549f3a7" />

6 - **Kies een installatieprofiel**

Kies **"Standard"** en klik op **"Save and continue"**.

<img width="750" height="400" alt="image" src="https://github.com/user-attachments/assets/21a2d64a-97df-4c9a-bb40-5cc3cd178713" />

7 - **Kies een Database**

Hier gaan we SQLite gebruiken, hier heb je geen extra container nodig, dit is de eenvoudigste optie voor lokaal werken.

<img width="750" height="400" alt="image" src="https://github.com/user-attachments/assets/d10bb156-f52d-4da3-b43b-ae5f945752be" />

8 - **Installatie afronden**

Drupal installeert zich automatisch. Daarna vul je in:

* **Sitenaam** - de naam van je website
* **Gebruikersnaam** - je beheerdersaccount
* **Wachtwoord** - kies een wachtwoord

Klik op **"Save and continue"** en je Drupal website is klaar!

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/ba10981d-8b1e-4db7-9df3-471c8410cfa5" />

***

# Bronnen

Als je problemen hebt bij het opstarten, kun je altijd deze bronnen raadplegen:

* https://hub.docker.com/_/drupal/

* https://drupalize.me/tutorial/install-drupal-locally-ddev

* With lando: https://docs.lando.dev/plugins/drupal/getting-started.html

# Mijn CV-pagina

## Stappenplan

1 - **Log in op Drupal**

Ga naar http://localhost:8080/user/login en log in met je beheerdersaccount.

2 - **Ga naar Content**

Klik in het bovenste menu op **"Snelkoppeling" **en dan op **"Add content"**.

<img width="461" height="80" alt="image" src="https://github.com/user-attachments/assets/2b4cfd15-04de-4a9f-a351-cbf14fd8fcc5" />

3 - **Kies een content type**

Kies **"Eenvoudige pagina"** als **content type** voor je CV pagina.

<img width="858" height="410" alt="image" src="https://github.com/user-attachments/assets/280819a2-fac8-457a-9f82-2664268e4fa5" />

4 - **Vul je CV in**

Zet de nodige informatie op in je pagina.

<img width="1158" height="650" alt="image" src="https://github.com/user-attachments/assets/422cbf09-d7f5-4c81-941e-1941e8ba0a07" />

5 - **Opslaan en pagina publiceren**

Klik onderaan op "Save" om de pagina op te slaan en vinkje op publiceren.

<img width="399" height="139" alt="image" src="https://github.com/user-attachments/assets/58899767-7eff-4505-befe-5810dc835bea" />

6 - **Eindresultaat**

Je CV pagina is nu zichtbaar op je Drupal website.

<img width="1000" height="1500" alt="screencapture-localhost-8080-node-2-2026-05-27-19_56_20" src="https://github.com/user-attachments/assets/f45b89b7-b3a1-4fe0-9c21-5539ba4a3dba" />

