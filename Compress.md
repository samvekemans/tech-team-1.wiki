## Keuze van het topic voor back-end
Voor het back-end topic heb ik gekozen om compress toe te passen in het project. Ik heb dit onderwerp gekozen uit de lijst met topics die is aangereikt vanuit de project-tech Github pagina. Het leek mij een leuk onderwerp omdat het best handig is om je bestanden die je naar de server stuurt en weer ophaalt te compressen zodat de pagina's sneller worden geladen en de ervaring voor de gebruiker ook fijner is.

## Gebruik van het compress topic in het project

### Package van npm
Op de website https://www.npmjs.com/package/compression heb ik de package gedownload die ik ga gebruiken voor het topic. Deze package moet worden geïnstalleerd met gebruik van de terminal. Ik heb deze package gekozen omdat het één van de meest populaire packages is wat er op wijst dat het goed gebruikt kan worden. Daarnaast is de documentatie voor het gebruik van de package goed te volgen en te implementeren in het project.

### Installeren van de compression package
Om de package op de juiste manier te installeren moet er eerst worden genavigeerd naar de lokale rootfolder waar het project zich in bevindt, bijvoorbeeld: <code>C:\Users\username\bestanden\rootfolder></code>.
Daarna kan er in de terminal met de volgende command <code>npm install compression</code> voor worden gezorgd dat de package wordt geïnstalleerd.

### Implementeren van de compression in het project
Om apart te werken van de main branch van het project heb ik een 'compress' branch aangemaakt vanuit de main en deze lokaal gecloned zodat ik er in Visual Studio Code mee kan werken. 
De code voor de compression zal in de server.js moeten worden geplaatst om correct te worden uitgevoerd. Dit kan ook in een apart bestand wat later in de server.js wordt geïmporteerd wat in dit geval is gedaan. Om ervoor te zorgen dat compression kan worden gebruikt, is het volgende nodig in het bestand: 
```
const compression = require('compression');
```

