
![image](https://user-images.githubusercontent.com/94470249/175825858-185202e9-95a8-4051-9037-24dbabdfe990.png)


# Wat is "Browsersync"

Browsersync is een module die ervoor zorgt dat je heel makkelijk je website kan testen op verschillende browsers en OS. Als je een server open heb staan op Firefox en Google Chrome, kan je op 1 browser een beweging maken en dat gaat live mee met de andere browser. Zo kan je verschillende apparaten/browsers koppelen aan elkaar en kan je ze allemaal live testen of alles werkt. De andere feature dat browsersync biedt is het live reload feature. Dit kan heel handig zijn tijdens het bouwen van je website. Als de veranderingen opgeslagen zijn hoef je niet meer handmatig de website te herladen maar zorgt Browsersync alles voor een snellere en betere workflow. 

## Waarom heb ik gekozen voor Browsersync ?

Sinds er bij Front-end geen topics waren om uit te kiezen leek het mij interessant om te kijken of er tools waren om de workflow te verbeteren. Sinds er al gebruik gemaakt wordt van Gulp, leek het mij ook handig om Browsersync te gebruiken sinds het ook Gulp ondersteunt. Tijdens het her-designen van de website kan dit heel veel tijd schelen en daar ben ik wel een voorstander voor.

Browsersync kijkt dus naar alle aangewezen bestanden, mocht daar een verandering zijn gemaakt en opgeslagen worden. Word er meteen een signaal gestuurd naar de browser en veranderd het live mee.

<img width="840" alt="Screenshot 2022-06-22 at 11 39 59 PM" src="https://user-images.githubusercontent.com/94470249/175143606-bb381e06-9562-4a50-930c-8120d9c104b8.png">
<img width="840" alt="Screenshot 2022-06-22 at 11 40 51 PM" src="https://user-images.githubusercontent.com/94470249/175143747-a79a344b-e20f-471a-b98b-182c1d56ac7f.png">

## Waarom Browsersync ? 

Er zijn alternatieve tools die het zelfde doet zoals: LiveReload. LiveReload doet wat zijn naam zegt, het live reloaden van een webpagina na een verandering. Browsersync heeft dus een extra feature dat heel handig is voor het testen van een webdevelopment, daarnaast heeft is er geen andere tools die synchroniseerd met browsers en ook live naar de bestanden kijkt voor veranderingen. Browsersync is ook ondersteunt met buildtools zoals: Gulp of Grunt. Wij hebben als team ook van te voren besproken om Gulp te gebruiken als buildtool dus is Browsersync ideaal voor gebruik tijdens het herbouwen van de website. 

## Meerdere scripts runnen

Na installatie van Browsersync moest ik een manier vinden om de Node.js server op te starten maar ook Browsersync die op een poort let. Daarbij heb ik "npm-run-all" module geïnstalleerd om meerdere scripts te laten runnen. Ik heb deze module gekozen door [dit](https://stackoverflow.com/questions/64342041/browsersync-with-nodemon-and-express-server) artikel van Stackoverflow, omdat dit probleem was opgelost met npm-run-all module. Ook is er een andere module die gebruikt kan worden om dit probleem op te lossen zoals: Concurrently of Parallelshell. Deze drie tools doen essentiel hetzelfde alleen op een andere manier en andere tools bieden meer aan dan alleen meerdere scripts runnen. De twee bekendste zijn "npm-run-all" en "Concurrently" maar wat zijn de verschillen ? 

## NPM-Run-all vs Concurrently

Uit onderzoek blijkt beide projecten heel populair te zijn, waarbij Concurrently toch iets populairder is door de aantal weekelijkse downloads. Maar wat is het verschil dan ? Vanuit een [forum](https://github.com/open-cli-tools/concurrently/issues/180) wordt er verteld dat NPM-Run-All specifieker aangeroepen wordt sinds het verbonden is met een package.json. Dit blijkt extra informatie mee te geven aan "npm-run-all" tijdens het process. Ook heeft NPM Run All de mogelijkheid om scripts in een bepaalde volgorde te runnen ofwel "sequential". Dit geeft de development meer ruimte om specifiek aan te geven hoe een script moet runnen zowel tegelijk of op een bepaalde volgorde.  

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

[https://www.npmjs.com/package/npm-run-all](https://www.npmjs.com/package/npm-run-all)

[https://www.npmjs.com/package/concurrently](https://www.npmjs.com/package/concurrently)

[https://npmcompare.com/compare/concurrently,npm-run-all,parallelshell](https://npmcompare.com/compare/concurrently,npm-run-all,parallelshell)
