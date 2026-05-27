# Inleiding

## Wat is Drupal ?

**Drupal** is een **open source** Content Management Systeem, ook wel **CMS** genoemd. Het feit dat het een **open source** CMS is, betekent simpelweg dat de code van **Drupal** openbaar is. Iedere programmeur op de gehele wereld kan aan de code werken. Dit betekent simpelweg dat iedere programmeur Drupal kan verbeteren en uitbreiden. Ook is Drupal een Content Management Framework, ook wel **CMF** genoemd

## Waarom heb ik Drupal gekozen ?

Ik heb gekozen voor **Drupal** omdat het is een **veilig en betrouwbaar** **CMS** waarmee je gemakkelijk **verschillende content-types kan beheren zoals blogs, cases en video's.** Het is ook **open-source**, wat betekent dat een grote gemeenschap van ontwikkelaars bijdraagt aan de verbetering en beveiliging van het platform. Daarnaast scoort Drupal goed op **SEO-vriendelijkheid**, wat interessant is voor het genereren van **potentiële leads**.

## Belangrijkste concepten van Drupal:

* 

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

* Sitenaam - de naam van je website
* Gebruikersnaam - je beheerdersaccount
* Wachtwoord - kies een wachtwoord

Klik op **"Save and continue"** en je Drupal website is klaar!

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/ba10981d-8b1e-4db7-9df3-471c8410cfa5" />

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

