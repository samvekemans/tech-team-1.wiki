# Gulp-imagemin en gulp-webp in gulp

## Wat is Gulp-imagemin en gulp-webp?

### Gulp-imagemin
Met gulp-imagemin is het mogelijk om imagemin te integreren in een gulpfile.js zodat dit samen kan worden gevoegd met andere functies bij het opstarten van de pagina. Gulp-imagemin is een package waarbij het mogelijk is om images in de bestanden van de applicatie te minifyen (de bestandsgrootte aanzienlijk kleiner maken), waardoor deze sneller geladen worden in de browser. Gulp-imagemin komt met een aantal standaard plugins voor bestandstypen als: png, jpeg, gif en svg. 

### Gulp-webp
Met gulp-webp is het mogelijk om webp te integreren in een gulpfile.js net als imagemin. Met de package gulp-webp is het mogelijk om images in de bestanden van de applicatie om te zetten naar een .webp format. Dit is een format wat goed geschikt is voor het web waarbij de bestandsgrootte van de images ook aanzienlijk kleiner wordt, en dus sneller worden geladen.

## Keuze van het topic voor front-end
Voor het onderwerp van front-end heb ik gekeken wat ik kan doen om de performance van de applicatie te verbeteren. In het project is het mogelijk voor de gebruiker om zelf een bestand aan de applicatie toe te voegen om te worden gebruikt als profielfoto. Het leek een goed idee om deze bestanden direct te compressen met behulp van een minify package als imagemin en webp om ervoor te zorgen dat alle afbeeldingen direct zo klein en goed mogelijk worden omgezet. Omdat de packages ook te integreren zijn met gulp, vond ik het ook wel interessant om te weten te komen hoe dit werkt.

## Gebruik van gulp-imagemin

### Installeren van gulp-imagemin
Gulp-imagemin is een package die te vinden is op de website van npm: https://www.npmjs.com/package/gulp-imagemin. Om de package om de juiste plek te installeren moet er in de terminal worden genavigeerd naar de rootfolder van het project, dit ziet er ongeveer zo uit: <code>C:\Users\username\bestanden\rootfolder></code>. Vervolgens kan in de terminal met de volgende command: <code>npm install --save-dev gulp-imagemin</code> de package worden gedownload. De package wordt opgeslagen onder de dev-dependencies in de package.json file.

### Implementeren van gulp-imagemin
Voor het implementeren wordt er gewerkt in een gulpfile.js. Hierbij worden er eerst variabelen gemaakt om gulp-imagemin en bijbehorende plugins te importeren in gulpfile.js.
```javascript
const gulp = import('gulp');
const imagemin = import('gulp-imagemin');
const { src, dest } = require('gulp');
const {gifsicle, mozjpeg, optipng, svgo} = import('gulp-imagemin');
```

Ook wordt er een variabele aangemaakt om de paden van de mappen waar de images zich in bevinden en naartoe moeten worden gestuurd vast te stellen.
```javascript
const paths = {
    images: {
        src: './public/images/*',
        dest: './public/dist/images',
        webp: './public/dist/images/webp'
    }
}
```

Vervolgens kan er de volgende code worden gebruikt om images uit een bron map met <code>.pipe</code> te minifyen. Hierbij zijn ook de plugins van gulp-imagemin toegevoegd in de functie.
```javascript
exports.default = () => {
    return src(paths.images.src)
    .pipe(imagemin([
        gifsicle({interlaced: true}),
        mozjpeg({quality: 75, progressive: true}),
        optipng({optimizationLevel: 5}),
        imageminWebp({quality: 75, method: 3}),
        svgo({
            plugins: [
                {
                    name: 'removeViewbox',
                    active: true
                },
                {
                    name: 'cleanupIDs',
                    active: false
                }
            ]
        })
    ]))
    .pipe(dest(paths.images.dest))
};
```

## Gebruik van gulp-webp

### Installeren van gulp-webp
gulp-webp is ook een package die te vinden is op de volgende Github pagina: https://github.com/sindresorhus/gulp-webp. Om de package om de juiste plek te installeren moet er in de terminal worden genavigeerd naar de rootfolder van het project, dit ziet er ongeveer zo uit: <code>C:\Users\username\bestanden\rootfolder></code>. Vervolgens kan in de terminal met de volgende command: <code>npm install --save-dev gulp-webp</code> de package worden gedownload. De package wordt opgeslagen onder de dev-dependencies in de package.json file.

### Implementeren van gulp webp
Voor het implementeren van gulp-webp wordt er in hetzelfde gulpfile.js bestand gewerkt waar ook gulp-imagemin in is toegevoegd. Voor gulp-webp wordt een nieuwe variable toegevoegd om gulp-webp te importeren in het bestand.
```javascript
const webp = require('gulp-webp');
```

Hierna kan gulp-webp worden gebruikt om de geminifyde images om te zetten naar een .webp format. Dit kan worden gedaan met de volgende code waarmee de images door een nieuwe <code>.pipe</code> worden gehaald.
```javascript
exports.default = () => {
    return src(paths.images.src)
        .pipe(webp())
        .pipe(dest(paths.images.webp)) 
};
```

De bovenstaande code die wordt gebruikt met gulp-imagemin en gulp-webp werken goed en worden ook door de <code>exports.default</code>