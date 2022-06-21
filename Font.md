# Font optimalisatie
Ik ben eerst onderzoek gaan doen naar verschillende manieren om je fonts zo snel mogelijk in te laten. Ten eerste had ik een NPM package gevonden die connect-fonts heet. Hiermee ben ik aan de slag gegaan. 

## Connect-fonts
Door middel van middleware en het inladen van fonts die gecompressed zijn. Ik had ten eerste een config geschreven:

```js
const fontMiddleware = require('connect-fonts');
const opensans = require('connect-fonts-opensans');

const setup = () =>
  fontMiddleware.setup({
    fonts: [opensans],
    compress: true,
  });

module.exports = setup;
```

In deze config is benoemd dat je gebruik maakt van connect-fonts en van de font opensans. Ook geef ik aan dat ik de font wil compressen.
Hiernaast moest er ook een stukje html in de head:

```html
<link href="/opensans-regular/fonts.css" type="text/css" rel="stylesheet" />
```
Hier geef je aan waar de font zal plaatsnemen. 

### Hoe goed het werkte
Ik merkte dat er weinig verschil was met het orginele css bestand, we deden het eerst doormiddel van een @import in css. Dit was iets minder snel maar ik denk dat dit kwam doordat het css file al gecompressed werd door gulp. 
Echter als je geen gebruik zou maken van gulp of andere css compress is dit wel erg snel en ik zal het zeker ook wel ooit gaan gebruiken.

[[/images/font.png|fonts]]

[[/images/css.png|css]]
Hierdoor was het verschil niet te merken en was ik dus niet tevreden. Ook was het erg lastig om gebruik te maken van andere fonts dan Open Sans.
Dus ben ik gaan zoeken naar alternatieven.

## Google fonts
Ik had een artikel gevonden die ging over het verbeteren van de snelheid van google fonts. Er zijn een aantal dingen die je kunt toevoegen en waar je over na kunt denken bij het toevoegen van google fonts. 
In het artikel stond bijvoorbeeld dat je beter met een `link` tag kan werken dat een `@import`. Hier zijn namelijk meer opties voor en je css zal appart worden geladen van de font. 
Ook kan je een `preload` toevoegen met een `href`.

[[/images/explaination.png|explaination]]
Je ziet op het eerste plaatje dat het eerst wacht tot de DNS/TCP/TLS call klaar is tot het de rest gaat ophalen. Maar dit is alleen maar verloren tijd. Doormiddel van de `preconect` gaat dit eigenlijk gewoon tegelijk zoals je ziet in het tweede plaatje.

Dus dit is hoe ik nu mijn google font ophaal:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fascinate&family=Roboto:wght@100;300;400;500;700;900&display=swap" rel="stylesheet">
```

Ik merkte dat dit een stuk sneller was vergeleken de connect-fonts package zoals je kunt zien:

[[/images/compair.png|comparison]]

### Bronnen:
https://sia.codes/posts/making-google-fonts-faster/
https://hacks.mozilla.org/2013/03/fantastic-front-end-performance-part-3-big-performance-wins-by-optimizing-fonts-a-node-js-holiday-season-part-8/
https://www.npmjs.com/package/connect-fonts
