# Travis CI

## Wat is continuous integration
Continuous integration is het automatiseren van jou applicatie.
Een goed voorbeeld is als je iets pushed op github zal de CI dit meteen zien en beginnen met testen.
Hij test jou applicatie dan binnen een virtual machine, hierbinnen kan je zelf testen schrijven en een eslint toevoegen. 
Als er fouten zijn zal hij dit melden, jij kunt dit dan oplossen en het opnieuw pushen. 
Als er geen fouten zijn zal hij jou applicatie meteen doorpushen naar bijvoorbeeld heroku. Hierdoor is alles aan elkaar gekoppeld en geautomatiseerd.

[[/images/travis.png|travis]]

## Travis CI 
Ik heb gebruik gemaakt van travis CI.
Eerst heb ik travis CI gekoppeld aan mijn github. Hierna ben ik de documentatie gaan volgen van travisCI nodejs.
Dit verliep niet soepel omdat ik tegen veel dingen aanliep in mijn terminal. 
Het inloggen via de terminal lukte vaak niet, maar na veel onderzoek is het uiteindelijk wel gelukt. 

Na het inloggen met github op tavisCI ben ik begonnen met een `.travis.yml` file. Hierin staat alle configuratie van het travisCI. 
Ook staat hierin de connectie met heroku maar hierover vertel ik zo meer

```js
language: node_js
node_js:
- 16
scripts:
- npm test
- npm run lint

before_deploy:
  - rvm $(travis_internal_ruby) --fuzzy do ruby -S gem install faraday -v 1.8.0

deploy:
  provider: heroku
  api_key:
    secure: API_KEY
  app: tech-team-1
  on:
    repo: samvekemans/tech-team-1
    branch: main
  skip_cleanup: 'true'
```
Zoals je kunt zien zeg ik eerst dat de taal van de applicatie nodejs is. Hierna geef ik aan welke versie van nodejs wij gebruiken (versie 16). Hierna run ik scripts, je hebt een `npm test`. Hierin runt travisCI alle testen die je hebt geschreven, ik heb zelf geen testen geschreven. Mijn `npm test` is dus gewoon `node server.js`. Hiermee zie je wel of je de applicatie kan starten zonder foutmeldingen.
Verder run ik `npm run lint`, hiermee checked travisCI of alles goed is geschreven en of er geen fouten zijn van eslint. 

### Heroku

Hierna maakt travisCI verbinding met heroku, je ziet ten eerste een before_deploy: `rvm $(travis_internal_ruby) --fuzzy do ruby -S gem install faraday -v 1.8.0`. Hierin word er een bepaalde versie geupdated en er gebeuren nog een aantal andere dingen. Er was steeds een foutmelding en door deze command te runnen werkte travisCI wel.
Hierna deployed travisCI als er geen foutmeldingen zijn op heroku. Hij doet dit door een hiervoor geef je een `provider` aan namelijk heroku. Hierna geef je een `API_KEY` mee. Je zegt hierna welke app het is op heroku en als laatste welke repo en welke branch je accepteerd.
