## API OAUTH
Mijn eerste plan als back-end onderwerp was om een API toe te voegen met OAUTH. Ik begon hieraan door een calender API van google toe te voegen. Ik had twee youtube tutorials over gevolgd en was daar na heel lang vastlopen eindelijk op 3/4de van een filmpje tot ik het met mijn groepje besprak en de API eigenlijk toch niet handig was om toe te voegen. Dit was omdat je moest inloggen met Google bij de API niet handig is, omdat de gebruikers zich anders twee keer moeten inloggen om de app te gebruiken. 1x bij onze site en 1x dus bij Google. Hierdoor hadden we dus de Google APi geschrapt en had ik een ander onderwerp gekozen namelijk error handeling.

Hieronder zie je de code die ik voor de Google API al had geschreven. Dit was nog niet af, alleen heb ik er wel al iets uit geleerd. Ik had bijvoorbeeld al gewerkt met API sleutels aanvragen via console.cloud.google.com/apis en begon ik met de opzet om een afspraak in te kunnen plannen met de API.

### Javascript code
```js
const { google } = require('googleapis')

const { Oauth2 } = google.auth

const oAuth2Client = new Oauth2('275967408951-rj77hlgeriqrfe13qtitucqa548ecfvv.apps.googleusercontent.com', 
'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')

oAuth2Client.setCredentials({ refsresh_token: 
    '1//048w3wg02rY4QCgYIARAAGAQSNwF-L9Ir-TBDIAeEb91vsCxfzwMLwlS6JU0RBzHWQ6O0kMPIjSaEiMSMRI9UwmydYcVHTKd-FoA',})

const calandar = google.calandar({ version: 'v3', auth: oAuth2Client })

const eventStartTime = new Date()
eventStartTime.setDate(eventStartTime.getDay() + 2)

const eventEndTime = new Date()
eventEndTime.setDate(eventEndTime.getDay() + 2)
eventEndTime.setMinutes(eventEndTime.getMinutes() + 45)

const event = {
    summary: 'Datum prikker',
    //kan hier een locatie toevoegen
    description: 'afspraak met ...',
    start: {
        dateTime: eventStartTime,
        timeZone: 'Netherlands',
    },
    end: {
        dateTime: eventEndTime,
        timeZone: 'Netherlands',
    }
    colorId: 1,
}

calandar.freebusy.query({
    resource: {
        timeMin: eventStartTime,
        timeMax: eventEndTime,
        timeZone: 'Netherlands',
        item: []
    },
}, (err, res) => {})
```

## Error handeling
Error handeling via Node gaat via exceptions. Exceptions worden gemaakt via een "Throw" trefwoord. Dit ziet er zo uit:

``` Javascript
throw new Error('This is an error message');
```

Vervolgens om de error te verwerken kun je verschillende manieren gebruiken.

1. Try/catch statement
Bij een try catch statement schrijf je je code in de try and in de catch verwerk je de error. 


Een try catch statement ziet er zo uit:
```js
try {
  // lines of code
} catch (e) {}
```

2. uncaughtException
Deze manier van errors verwerken is voor bij errors waar het niet duidelijk is waar ze van vandaan komen. 


Een uncaughtException ziet er zo uit: 

```js
process.on('uncaughtException', err => {
  console.error('There was an uncaught error', err);
  process.exit(1); // mandatory (as per the Node.js docs)
});
```

3. promises
Bij promises kun je je code meerdere dingen laten doen en pas aan het einde de error afhandelen. 


Promises zien er zo uit:
```js
doSomething1()
  .then(doSomething2)
  .then(doSomething3)
  .catch(err => console.error(err));
```

4. async/await
Dit gebruik je ipv Try/catch statements en ziet er ongeveer zo uit:


```js
async function someFunction() {
  try {
    await someOtherFunction();
  } catch (err) {
    console.error(err.message);
  }
}
```

Na te hebben besproken met mijn groepje waar het belangrijk was om error handeling te hebbenkwamen we uit op twee punten. De eerste was bij de gebruikers details pagina. Hier als je het ID van de gebruiker veranderd naar een ID dat niet bestaat crashed de hele server.
Dit heb ik veranderd met een try catch statement. Zie hieronder. Hierin heb ik in de try de gegevens die de browser moet ophalen gezet en in de catch dat  wanneer er een error is je weer naar de gebruikers pagina wordt geleid.


```js
const User = require('../models/user');

const detail = async (req, res) => {
  try {
    const activeAcc = await User.findById(req.user).exec();
    const careTradesTitle = 'Mijn eigenschappen:';
    const oldTradesTitle = 'Wat de ouderen verwacht van jou:';
    const user = await User.findById(req.params.userId).exec();
    const title = user.name;

    res.render('pages/user-detail', {
      activeAcc,
      user,
      oldTradesTitle,
      careTradesTitle,
      title,
    });
  } catch (error) {
    res.redirect('/');
  }
};

module.exports = detail;
```

## Bronnen
- https://www.youtube.com/watch?v=c2b2yUNWFzI&t=475s
- https://www.youtube.com/watch?v=tNo9IoZMelI&t=256s
- https://www.youtube.com/watch?v=zrLf4KMs71E&t=1950s
- https://nodejs.dev/learn/error-handling-in-nodejs
- https://www.youtube.com/watch?v=bVpCUyQTTJQ
- https://javascript.info/async-await#:~:text=The%20await%20keyword%20before%20a,Otherwise%2C%20it%20returns%20the%20result.