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
Ik merkte dat er weinig verschil was met het orginele css bestand, we deden het eerst doormiddel van een @import in css. Dit was iets minder snel maar ik denk dat dit kwam doordat wij al gebruik maakte van gulp css compress.

[[/images/font.png|fonts]]

[[/images/css.png|css]]
Hierdoor was het verschil niet te merken en was ik dus niet tevreden. Ook was het erg lastig om gebruik te maken van andere fonts dan Open Sans.
Dus ben ik gaan zoeken naar alternatieven.

## 

https://hacks.mozilla.org/2013/03/fantastic-front-end-performance-part-3-big-performance-wins-by-optimizing-fonts-a-node-js-holiday-season-part-8/
https://www.npmjs.com/package/connect-fonts
