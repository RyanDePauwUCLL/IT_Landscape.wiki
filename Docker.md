# Wat is Docker ?

Docker is een Open Source platform waarmee software-ontwikkelaars en IT-beheerders applicaties eenvoudig kunnen ontwikkelen, verpakken en distribueren in containers.

# Wat is een Docker container?

Een container is een apart proces op je computer dat volledig is afgeschermd van alle andere processen op de hostcomputer. Deze afscherming maakt gebruik van kernel-namespaces en cgroups, functies die al geruime tijd in Linux aanwezig zijn. Docker heeft ervoor gezorgd dat deze mogelijkheden toegankelijk en gebruiksvriendelijk zijn geworden.

# Installatie-Instructies

Je installeert eerst Docker Desktop via deze link:

https://www.docker.com/products/docker-desktop/

* Na installatie open je Docker Desktop

<div style="display: flex; gap: 15px;">
<img width="641" height="357" alt="image" src="https://github.com/user-attachments/assets/22070eb0-2bd0-4cd6-88fc-8a246acdabe8" />
<img width="605" height="358" alt="image" src="https://github.com/user-attachments/assets/0f54dc2d-5192-45ee-82bd-42f3af520fb6" />
</div>

* Dan voer je deze commando uit: "**wsl --update**" in je Terminal
* Dan voer je deze commando uit om Docker Desktop te starten: "**docker run -dp 80:80 docker/getting-started**"



