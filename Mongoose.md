# Mongoose
Ik heb onderzoek gedaan op Mongoose om specifieke schemas te schrijven in combinatie met MongoDB. Met Mongoose kan je specifiekere data meegeven in MongoDB, wat efficiënter is dan MongoDB. 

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