
![image](https://user-images.githubusercontent.com/94470249/175785245-18ce72df-9ef1-46ab-b367-6d0a0c7edcca.png)


# Mongoose
Mongoose is een Node.js gebaseerd ODM (Object Data Modeling) module. Het is een extentie dat samenwerkt met MongoDB om een specifiekere schema te schrijven binnen je database. Mongoose zorgt voor een snellere en efficienter workflow en maakt het makkelijk voor een developer om heel nauwkeurig te bepalen welke data er binnenkomt, daarnaast kan je relaties maken binnen je data en kan je volledig zelf bepalen welke data bij welke categorie hoort. Je kan ook bepalen wat voor data type het is en of bepalen wat voor eisen er zijn gesteld voor je data model en daarmee kan je heel overzichtelijk werken binnen MongoDB met Mongoose. 

## Waarom "Mongoose" voor Back-end ? 

Na het bespreken met mijn team welke topics handig zou zijn voor onze project heb ik persoonlijk voor Mongoose gekozen. Dit leek mij wel interessant nadat ik heb gelezen wat Mongoose precies was. Het moduleren van een database en daarbij een duidelijkere overzicht te krijgen wat voor informatie er verwacht wordt en welke informatie wij nodig hebben om een "feature" te maken. In combinatie met de "like feature" was dit ook erg interessant om van te voren te bedenken welke data er nodig om voor een feature.

## Hoe werkt Mongoose ?
```js
const mongoose = require('mongoose');
const { Schema } = mongoose;
const userSchema = new Schema({
```
Om verbinding te maken met de module van Mongoose moet er eerst een verbinding maken door middel van deze config. Dit geeft ook aan dat er een schema geschreven wordt met 
```js 
const userSchema = new Schema({ 
```
Om te weten welke data nodig is voor Mongoose heb ik gekeken naar MongoDB. 

<img width="1389" alt="Screenshot 2022-06-22 at 11 41 18 AM" src="https://user-images.githubusercontent.com/94470249/174998306-98f274a7-b365-457b-8bc5-2fe3bf06854b.png">

Hier boven is een voorbeeld data/user met alle informatie dat met een user meegegeven wordt. Met Mongoose wordt hier de schema opgezet en kan daarbij heel makkelijk een datatype meegeven aan een user. Zoals: lat, lon, name, etc. 

Het werd heel simpel toegepast omdat we een simpele formulier hebben met de gegevens van een user.

```js
const userSchema = new Schema({
  account: {
    type: String,
    required: true,
  },
  lat: {
    type: String,
    required: false,
  },
  lon: {
    type: String,
    required: false,
  },
  name: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
  },
  hashedPassword: {
    type: String,
    required: true,
  },
  age: {
    type: Number,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  help: {
    type: Array,
    required: true,
  },
  pictureUser: {
    type: String,
    required: false,
  },
  zipcode: {
    type: Array,
    required: true,
  },
  houseNumber: {
    type: Number,
    required: true,
  },
  province: {
    type: String,
    required: true,
  },
  city: {
    type: String,
    required: true,
  },
  street: {
    type: String,
    required: true,
  },
  oldPersonTrades: {
    type: Array,
    required: false,
  },
  careGiverTrades: {
    type: Array,
    required: false,
  },
  createdAt: {
    type: String,
    required: true,
  },
  verified: {
    type: String,
    required: true,
  },
  likes: {
    type: Array,
    required: false,
  },
});

const User = mongoose.model('User', userSchema);

module.exports = User;
```

Met de data dat eerst gemaakt is met MongoDB, heb ik hem omgezet naar een Mongoose schema model. Om functies te schrijven met een specifieke query maakt Mongoose gebruik van zijn eigen syntax die op MongoDB syntax lijkt zoals: 

```js
const activeAcc = await User.findById(req.user)
```

Mongoose biedt verschillende queries aan om data aan te passen van de MongoDB Database. Zo hoef je niet telkens naar MongoDB te gaan en daarbij data veranderen, Mongoose heeft al queries en functies die data verwijderen of aanpassen zonder een hele functie te schrijven. 

## Bronnen
[https://mongoosejs.com/docs/queries.html](https://mongoosejs.com/docs/queries.html)

[https://youtu.be/DZBGEVgL2eE](https://youtu.be/DZBGEVgL2eE)

[https://www.mongodb.com/developer/languages/javascript/mongoose-versus-nodejs-driver/](https://www.mongodb.com/developer/languages/javascript/mongoose-versus-nodejs-driver/)