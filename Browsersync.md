# Wat is "Browsersync"

Browsersync is een module die ervoor zorgt dat je heel makkelijk je website kan testen op verschillende browsers en OS. Als je een server open heb staan op Firefox en Google Chrome, kan je op 1 browser een beweging maken en dat gaat live mee met de andere browser. Zo kan je verschillende apparaten/browsers koppelen aan elkaar en kan je ze allemaal live testen of alles werkt. De andere feature dat browsersync biedt is het live reload feature. 

Browsersync kijkt dus naar alle aangewezen bestanden, mocht daar een verandering zijn gemaakt en opgeslagen worden. Word er meteen een signaal gestuurd naar de browser en veranderd het live mee.

<img width="840" alt="Screenshot 2022-06-22 at 11 39 59 PM" src="https://user-images.githubusercontent.com/94470249/175143606-bb381e06-9562-4a50-930c-8120d9c104b8.png">
<img width="840" alt="Screenshot 2022-06-22 at 11 40 51 PM" src="https://user-images.githubusercontent.com/94470249/175143747-a79a344b-e20f-471a-b98b-182c1d56ac7f.png">

## Hoe werkt het binnen dit project ?

Eerst moest ik de package/module ophalen van de website, dat doe ik door:
```npm
npm install browser-sync
```
Om het te laten werken, moest ik een script schrijven binnen de .json bestand. 

```json
"sync": "browser-sync start --proxy localhost:3000"
```
Deze script zorgt ervoor dat de browsersync gestart wordt en omdat dit project vanuit een node.js wordt gestart moet ik de script een proxy geven. Deze website wordt namelijk niet gestart met een ```index.html``` maar vanuit een ```node server.js```.

Daarna kwam ik het volgende probleem tegen, de browsersync heeft een standaard "watch" regel (watch = welke bestanden moet ik opletten voor verandering) voor alle .css, .js of .html bestanden. Maar omdat wij gebruik maken van allerlei bestandstype heb ik deze regel toegevoegd aan de script: ```--files=**/*```. Dit zorgt ervoor dat alle bestanden die er zijn, ge-"watched" worden. 

```json
"sync": "browser-sync start --proxy localhost:3000 --files=**/*"
```

Vervolgens het volgende probleem. Deze script runt alleen browsersync maar geen nodemon ```server.js```. Vanuit een tutorial had een andere module gevonden zogenaamd de ```npm-run-all```. Een module die meerdere scripts tegelijk of per stuk runt. Daar heb ik ook een nieuwe script voor gemaakt:

```json
"runall": "npm-run-all -p dev sync"
```
Alleen heb ik helaas dit niet kunnen laten werken, omdat er een probleem is met het verdelen van verschillende poorten. Op ```port: 3000```wordt ```server.js``` gedraait en wilt het vervolgens ook de browsersync op dezelfde port draaien.

<img width="865" alt="Screenshot 2022-06-22 at 11 53 24 PM" src="https://user-images.githubusercontent.com/94470249/175149939-2b420d93-41ff-4a93-af88-a3dd1b9b8cd7.png">

Dus als alternatieve manier is het mogelijk om dit te laten werken via 2 terminals. Waarbij eentje ```npm run dev```en de andere ```npm run sync``` is en dan wordt er automatische een ```localhost:3001``` aangemaakt die kijkt naar ```localhost:3000```. 3000 = server.js en 3001 = Browsersync die kijkt naar ```port: 3000```

## Bronnen:

[https://browsersync.io/docs/options](https://browsersync.io/docs/options)

[https://youtu.be/m-OFftNHNyc](https://youtu.be/DZBGEVgL2eE)

[https://stackoverflow.com/questions/64342041/browsersync-with-nodemon-and-express-server](https://stackoverflow.com/questions/64342041/browsersync-with-nodemon-and-express-server)

[https://www.npmjs.com/package/npm-run-all](https://www.npmjs.com/package/npm-run-all)

[https://youtu.be/q0E1hbcj-NI](https://youtu.be/q0E1hbcj-NI)
