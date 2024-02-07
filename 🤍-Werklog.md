# Week 1

In de eerste week van het tweede semester ligt de focus op het maken (en redesignen) van je visitekaartje met Node. 

- [x] Je hebt je visitekaartje gemaakt met Node
- [ ] Je kaartje gebruikt gegevens uit de REST API op whois.fdnd.nl
- [ ] Je kaartje is gepubliceerd via cyclic.sh
- [ ] Het eindresultaat en iteratieve werkwijze is gedocumenteerd in de Wiki

## 📆 5-02-2024 | Intro Node.js

Tijdens deze sprint ligt de focus op het werken met API's en Node. Hierbij hebben we vandaag dan ook een workshop gehad met introductie van Node en hoe je dit kan gebruiken om je visitekaartje hiermee te maken. Ik heb hierbij de stappen van de instructies gevolgd: 

- [x] _Navigeer naar nodejs.org en installeer de Node ontwikkelomgeving. Kies voor Node 20.11.0 LTS, download de benodigde bestanden en doorloop het installatieproces._
- [x] _Fork deze leertaak van [connect-your-tribe-profile-card](https://github.com/fdnd-task/connect-your-tribe-profile-card) en clone deze op jouw computer._
- [x] _Open deze leertaak in jouw editor (bijv. Visual Studio Code)._
- [x] _Open de terminal door de toetscombinatie `^` `(control + `) te gebruiken. Er opent een terminalscherm in de hoofdmap van jouw project._
- [x] _Voer in de terminal het commando npm install uit door het in te typen en op enter te drukken. Je gebruikt NPM, de Node Package Manager om een express inclusief alle afhankelijkheden te installeren._
_- [x] _Start het voorbeeld visitekaartje op door in de terminal het commando npm start uit te voeren. Als het goed is komt een melding te staan over het opstarten van de server: Application started on http://localhost:8000/, open deze url in je browser._
- [x] _Als het werkt zet je je server weer uit door in de terminal de toetscombinatie `^c` `(control + c)` in te voeren. Deze toetsencombinatie wordt in de terminal gebruikt om de huidige taak te stoppen en controle (vandaar de c) terug te krijgen van het programma._

Vervolgens ben ik bezig geweest met het overzetten van mijn oude visitekaartje naar Node. Dit heb ik gedaan volgens het stappenplan:

- [x] _Kopieer de CSS bestanden en alle afbeeldingen van jouw visitekaartje uit sprint 1 naar de /public map. Als je dat nodig vindt richt je mappen in onder /public, bijvoorbeeld /public/style voor je stylesheets en /public/images voor je afbeeldingen. Zoals in het college is uitgelegd zijn bestanden in de /public/ map bij het opstarten van jouw Node/Express omgeving bereikbaar op `http://localhost:8000`. Als je straks vanuit jouw HTML verwijst dan doe je dat dus naar `/style/style.css` als je CSS bestand in het mapje `/public/style/style.css` staat._
- [x] _Je gaat jouw HTML broncode uit elkaar halen en in drie delen opsplitsen: De hele sectie, inclusief de openen tag komen in /views/partials/head.ejs te staan. De en tags komen in `/views/partials/foot.ejs` te staan. Deze delen zetten we apart neer omdat ze op elke pagina in een site hetzelfde zijn. Met `Embedded JavaScript (EJS)` kunnen we deze delen includen en hoeven we onszelf minder te herhalen.. DRY FTW!_
- [x] _Zet de rest van de HTML van jouw visitekaartje in /views/index.ejs. Let op: overschrijf bij het kopiëren de eerste en laatste regel niet! De opdracht die je hier ziet is de EJS manier om bestanden te includen: `<%- include('./partials/head') %>` zegt zoveel als, neem de inhoud van het head.ejs bestand en plaats dat hier._
- [x] _Ga na of er eventueel extra code is die je als include wilt opnemen omdat het op meerdere pagina’s herhaald wordt, bijvoorbeeld een menu. Maak een extra bestand aan aan voor je menu `/views/partials/menu.ejs` en include het op dezelfde manier als bij (3)._

### WHOIS API

Na het overzetten van mijn visitekaartje in Node, ben ik mijn gegevens gaan invullen in de WHOIS API. Hierbij kan ik en anderen die hier gebruik van maken deze gebruiken voor zijn/haar project. 

<p align="center">
<img width="1300" alt="Scherm­afbeelding 2024-02-06 om 15 10 52" src="https://github.com/zainablfz/connect-your-tribe-profile-card/assets/144009548/a1d10b6b-c485-432d-89c0-61fa1111f4ea">
</p>

## 📆 6-02-2024 | Practicum visitekaartje met NodeJS

Vandaag heb ik het practicum van Justus gevolgd over NodeJS. Hier is hij in detail gegaan en uitgelegd over hoe dit werkt en wat er in het bestand `server.js` nou precies staat. Ik heb hiervan aantekeningen gemaakt: 




## 📆 6-02-2024 | Gegevens verwerken uit REST API

Na het practicum ben ik de data van de WHOIS API gaan verwerken in mijn code. Dit ziet er zo uit:



## 📆 7-02-2024 | Redesign visitekaartje

- [ ] Maak een schets voor jouw visitekaartje nieuwe stijl, denk aan alle lessen uit Semester 1: The Static Web.
- [ ] Maak een breakdown met goede HTML tags en wat hints over CSS en eventueel JS voor interactie.
- [ ] Geef met een afwijkende kleur aan welke gegevens uit whois.fdnd.nl komen.

### Breakdown schetsen

Ik heb besloten om een redesign te geven aan mijn profile card. Hiervoor heb ik eerst een breakdownschets gemaakt. 

### Figma 

Hierna heb ik dit in Figma gemaakt, om een beter beeld te krijgen van wat ik precies wil bouwen

## 📆 8-02-2024 | Bouwen visitekaartje


## 📆 8-02-2024 | Live zetten 

In dit project moeten wij het live zetten via cyclic.sh en heb ik hierbij dit stappenplan doorlopen:

- [ ] Check nog een laatste keer of alles lokaal werkt door je server op te starten.
- [ ] Commit en Push jouw project naar GitHub
- [ ] Meld je met behulp van GitHub aan bij [cyclic.sh](https://www.cyclic.sh/)
- [ ] Klik op [Deploy](https://app.cyclic.sh/#/deploy) en selecteer het tabblad Link Your Own om jouw project te publiceren.
- [ ] Zoek de juiste repository, connect-your-tribe-profile-card als je niets hernoemd hebt. Cyclic importeert jouw code en voert npm start uit.
- [ ] Er wordt een unieke naam voor jouw project gegenereerd, de naam van het voorbeeld is https://wandering-hare-overshirt.cyclic.app/.
 - [ ] Open je visitekaartje in je browser, check of alles werkt en voer daarna deze url in bij jouw repository op GitHub. Op deze manier kan je snel naar jouw visitekaartje navigeren.





 