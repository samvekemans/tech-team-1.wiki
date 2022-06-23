# 🥤 Gulp; Sass & Javascript - Stefan

<p align="center">
  <img width="10%" src="https://user-images.githubusercontent.com/94455025/175179634-03faa1db-ed65-40d9-950f-65680b518038.png" />
</p><br>

## Wat is Gulp

Gulp is een toolkit om dingen te automatischeren & voor het enhancen van de workflow. Met gulp werk je via een zogehete 'pipeline'. Ik heb de gewerkt in het 'gulpfile.js' aan de 'pipeline' voor Sass, de 'pipeline' voor javascript & de 'pipeline' voor de watch functie. Deze functie houdt veranderingen in mappen bij en bij een verandering voert hij de gulp functie uit van de desbetreffende src.

## Config Gulp

Om te beginnen met gulp heb je de volgende node_modules als devDependencies nodig:

-   gulp
-   sass
-   gulp-sass
-   gulp-autoprefixer
-   gulp-clean-css
-   gulp-concat
-   gulp-sourcemaps
-   gulp-uglify
-   gulp-line-ending-corrector

Deze devDependencies heb ik op deze manier gerequired:

```javascript
const { src, series, dest, watch, parallel } = require("gulp");
const sass = require("gulp-sass")(require("sass"));
const prefix = require("gulp-autoprefixer");
const minify = require("gulp-clean-css");
const leec = require("gulp-line-ending-corrector");

const concat = require("gulp-concat");
const sourceMaps = require("gulp-sourcemaps");

const uglify = require("gulp-uglify");
```

Na het installeren en requiren van deze devDependencies heb je een aantal variabelen nodig van de locaties waar de bestanden staan, en waar ze uiteindelijk naartoe moeten. Ik heb het variabel aangemaakt als object, omdat dit overzichtelijker is.

```javascript
const paths = {
	styles: {
		src: "./src/scss/*.scss",
		css: "./src/css",
		file: "./src/css/*",
		dest: "./public/dist/css",
	},
	scripts: {
		src: "./public/scripts/*.js",
		dest: "./public/dist/scripts",
	},
};
```

> Dit is alleen het variabel met de paths naar de stylesheets en scripts.

### Sass pipeline

Alle modules zijn nu klaar om gebruikt te worden. De sass pipeline bestaat uit twee onderdelen: het omzetten van sass naar css & het samenvoegen van verschillende css bestanden.

#### Sass omzetten naar css

In deze functie wordt als eerst gezogd naar de map met scss bestanden. Vervolgens maakt het een sourcemap van dit bestand. Om hierna de bestanden om te zetten in css. Na het omzetten wordt de sourcemap geschreven en de line ending corrector uitgevoerd. Na al deze functies worden de css bestanden in een andere map geplaatst. De functie hiervoor ziet er als volgt uit:

```javascript
function style() {
	return src(paths.styles.src)
		.pipe(
			sourceMaps.init({
				loadMaps: true,
			})
		)
		.pipe(sass())
		.pipe(prefix("last 2 versions"))
		.pipe(sourceMaps.write())
		.pipe(leec())
		.pipe(dest(paths.styles.css));
}
```

#### css betanden samenvoegen

Vervolgens worden de bestanden samengevoegd tot 1 bestand. Deze pipeline zoekt als eerste naar de css bestanden, en maakt van deze bestanden ook weer een sourcemap. Vervolgens worden de bestanden samengevoegd tot 1 "all.css" bestand. Wat hierna geminified wordt, dit betekend dat alle regels code naar de eerste regel van het bestand wordt verplaatst. Na het minifien wordt de sourcemap geschreven, maar ditmaal een een map naast het bestand. Na het schrijven van de sourcemaps wordt de line ending corrector weer uitgevoerd en het css bestand in een mapje gestopt. Dit is de code van de functie:

```javascript
function concatCss() {
	return src(paths.styles.file)
		.pipe(
			sourceMaps.init({
				loadMaps: true,
				largeFile: true,
			})
		)
		.pipe(concat("all.css"))
		.pipe(minify())
		.pipe(sourceMaps.write("./maps/"))
		.pipe(leec())
		.pipe(dest(paths.styles.dest));
}
```

### Javascript pipeline

De functie voor javascript is iets makkelijker dan de functie voor sass. De functie zoekt eerst naar alle javascript bestanden, om vervolgens een sourcemap te maken. Na het maken van de sourcemap wordt het bestand geuglified. Dit is hetzelfde als minifien, maar dan voor javascript. Na het uglifien wordt de sourcemap geschreven en alle javascript bestanden samengevoegd als 1 "all.js" bestand. De code voor de functie ziet er als volgt uit:

```javascript
function script() {
	return src(paths.scripts.src)
		.pipe(sourceMaps.init())
		.pipe(uglify())
		.pipe(sourceMaps.write())
		.pipe(concat("all.js"))
		.pipe(dest(paths.scripts.dest));
}
```

### Watch functie

Om de vorige functies uit te voeren bij elke verandering die er wordt gemaakt heb je een watch functie nodig. Ik heb deze functie gemaakt voor sass & javascript. De functie ziet er als volgt uit:

```javascript
async function watchTask() {
	watch(["src/scss/*.scss"], series(style, concatCss));
	watch(["public/scripts/*.js"], script);
}
```

> Ik heb series gebruikt bij de watch functie voor sass, omdat eerst de bestanden moeten worden omgezet naar css. Daarna moeten de bestanden pas worden samengevoegd.

---

## Bronnen

-   [Gulp](https://gulpjs.com/)
-   [Sass](https://sass-lang.com/)
-   [Gulp-sass](https://www.npmjs.com/package/gulp-sass)
-   [Gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer)
-   [Gulp-clean-css](https://www.npmjs.com/package/gulp-clean-css)
-   [Gulp-concat](https://www.npmjs.com/package/gulp-concat)
-   [Gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps)
-   [Gulp-uglify](https://www.npmjs.com/package/gulp-uglify)
-   [Gulp-line-ending-corrector](https://www.npmjs.com/package/gulp-line-ending-corrector)

-   [Video: gulpfile](https://www.youtube.com/watch?v=5Qm1awYyVtI)
-   [Video: gulpfile](https://youtu.be/tTrPLQ6nOX8)
