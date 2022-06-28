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

## Bronnen
- https://www.youtube.com/watch?v=c2b2yUNWFzI&t=475s
- https://www.youtube.com/watch?v=tNo9IoZMelI&t=256s
- https://www.youtube.com/watch?v=zrLf4KMs71E&t=1950s