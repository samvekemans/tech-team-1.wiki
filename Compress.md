# Compress
## Wat is compression?
Bij compression worden assets gecompressed die worden gestuurd naar de cliënt. Hierbij wordt de grootte van de response body flink worden verkleind waardoor de snelheid van de applicatie verbeterd. 

## Keuze van het topic voor back-end
Voor het back-end topic heb ik gekozen om compression toe te passen in het project. Ik heb dit onderwerp gekozen uit de lijst met topics die is aangereikt vanuit de project-tech Github pagina. Het leek mij een leuk onderwerp omdat het best handig is om je bestanden die je naar de server stuurt en weer ophaalt te compressen zodat de pagina's sneller worden geladen en de ervaring voor de gebruiker ook fijner is.

## Gebruik van het compress topic in het project

### Package van npm
Op de website https://www.npmjs.com/package/compression heb ik de package gedownload die ik ga gebruiken voor het topic. Deze package moet worden geïnstalleerd met gebruik van de terminal. Ik heb deze package gekozen omdat het één van de meest populaire packages is wat er op wijst dat het goed gebruikt kan worden. Daarnaast is de documentatie voor het gebruik van de package goed te volgen en te implementeren in het project.

### Installeren van de compression package
Om de package op de juiste manier te installeren moet er eerst worden genavigeerd naar de lokale rootfolder waar het project zich in bevindt, bijvoorbeeld: <code>C:\Users\username\bestanden\rootfolder></code>.
Daarna kan er in de terminal met de volgende command <code>npm install compression</code> voor worden gezorgd dat de package wordt geïnstalleerd.

### Implementeren van de compression in het project
Om apart te werken van de main branch van het project heb ik een 'compress' branch aangemaakt vanuit de main en deze lokaal gecloned zodat ik er in Visual Studio Code mee kan werken. 
De code voor de compression zal in de server.js moeten worden geplaatst om correct te worden uitgevoerd. Dit kan ook in een apart bestand wat later in de server.js wordt geïmporteerd wat in dit geval is gedaan. Om ervoor te zorgen dat compression kan worden gebruikt, is het volgende nodig in het bestand: 
```javascript
const compression = require('compression');
```
Vervolgens is er een functie aangemaakt waarin de code voor het compressen van de responses in komt te staan. Normaal gesproken kan dit in een server.js zonder functie, maar omdat de code in het compression.js bestand komt te staan zal er een functie moeten worden geëxporteerd naar de server.js. De code die voor het compressen van de responses nodig is:
```javascript
// aanroepen functie voor compression
startCompress();

// compressie van alle responses
function startCompress() {
  app.use(compression({
    // level van compressie vaststellen, 6 (of -1) is de default waarde (0 = geen compressie, 9 = max compressie), hoe hoger de level hoe langer de compressie kan duren.
    level: 6,
    // threshold vaststellen, waarde onder de aangeven bites worden niet gecompressed
    // 10KB
    threshold: 10 * 1000,
    // filter
    filter: (req, res) => {
      if (req.headers['x-no-compression']) {
        return false
      }
      // fallback naar de standaard filter
      return compression.filter(req, res);
    },
  }));
};

module.exports = { startCompress };
```

