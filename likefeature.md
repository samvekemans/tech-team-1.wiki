# "Like" feature

De like feature moet een feature voorstellen waarbij je als zorgmedewerker of ouder een persoon kan liken afhankelijk van de gewenste karakteristieken. Hierbij kan de gebruiker mensen toevoegen, weghalen en of inkijken van gebruikers. 

## Waarom een "Like" feature

Nadat we met het team door de website zijn doorgelopen hadden we een aantal features bedacht zoals: Een lijst met likes, account instellingen aanpassen, filteren van een zoekresultaat of een gesprek voeren. We hebben gekozen voor een "Like" functie omdat het ons het meest toepasbaar leek. Dit maakte het project wat vollediger omdat er meer interactie was tijdens een demo. Ook vanuit een technische optiek, leek het ons ook een leuke uitdaging om deze feature te maken.

## Hoe hebben we dit aangepakt ? 

Eerst was het belangrijk om te weten hoe de hele website en database in elkaar zat. Omdat het een omgeving was van een ander student, moest ik lezen hoe het systeem van te voren werkte. In versie 1: waren alle gebruikers in de database op de index pagina getoont in elke account type. Er zijn 2 account types: een "zorgmedewerker" of "ouderen". Afhankelijk welke account type je heb, krijg je tegenovergestelde type daarvan te zien. Voordat er enige verandering was gemaakt was er een "schema" gemaakt met Mongoose, waarbij een dataset naam niet overeen kwam met de gegeven dataset naam binnen de functie. 

```js
const User = require("../models/user");

const users = async (req, res) => {
    const activeAcc = await User.findById(req.user)
    const accountType = activeAcc.account
    let oldTradesTitle = "Mijn eigeschappen:";
    if (accountType == "zorgmedewerker") {
        const query = {
            account: "ouderen",
        };
        const users = await User.find(query);
        res.render("pages/users", {
            users,
            oldTradesTitle,
            activeAcc,
        });
    } else {
        const query = {
            account: "zorgmedewerker",
        };
        const users = await User.find(query);
        res.render("pages/users", {
            users,
            oldTradesTitle,
            activeAcc,
        });
    }
};

module.exports = users
```

Met deze code hebben we eerst ervoor gezorgd dat er een splitsing was tussen de account types. 

## Na de splitsing

Na het maken van de splitsing, heb ik samen met Stefan een logica opgebouwd hoe we de "likings" systeem bouwen. De eerste stap was om een button te zetten bij elke user.

```html
<form action="/users" method="post">
    <button name="favorite" type="submit" value="<%= user._id %>" class="btnHeart">
</form>
```
Met de ```name="favorite``` is er een unieke naam met de knop die verbonden is met de ```userPost.js``` bestand. Die geeft aan wat er gebeurd als er op de knop gedrukt wordt. 

```js
const User = require('../models/user');
const arrayify = require('array-back');

const userPost = async (req, res) => {
    // Constante van gebruiker en likes
    const idLoggedUser = req.user
    const idLikedUser = req.body.favorite

    // ingelogde gebruiker ophalen met findById
    const user = await User.findById(idLoggedUser);

    // check naar likeArray uit database
    const likes = user.likes

    const arrayUserLikes = arrayify(likes)
    const arrayidLikedUser = arrayify(idLikedUser)

    const concat = arrayUserLikes.concat(arrayidLikedUser)

    console.log(concat)

    // // Maak een identieke lijst -> allemaal verschillende id's
    const newSet = new Set(concat)
    // // Maak een array van de set.
    const likeWork = arrayify(newSet)

    // parameters voor mongoose
    const change = {
        likes: likeWork
    };

    console.log(likeWork)

    // // Functie likes aanpassen
    await User.findByIdAndUpdate(req.user, change).exec(function () {
        console.log("gelukt")
    });

    res.redirect("/")
}

module.exports = userPost
```

<img width="514" alt="Screenshot 2022-06-23 at 2 05 45 AM" src="https://user-images.githubusercontent.com/94470249/175180475-ac5bdec7-ba35-4b2f-8dcf-85ff41a34b68.png">

De logica is als volgt: Er wordt een check gemaakt welke account is ingelogd op de website ofwel ```idLoggedUser```, daarna wordt er een check gemaakt welke ID er gekoppeld is aan de knop ```idLikedUser```. Met ```idLikedUser``` is er meteen koppeling gemaakt met de knop ```name: favorite``` met ```req.body.favorite```. De checks die beide zijn gemaakt wordt door ```arrayify``` allebei een array getransformeerd. Waarbij ik met de onderstaande code beide arrays tot 1 array combineer. 
```js
const concat = arrayUserLikes.concat(arrayidLikedUser)
```
Daarna wordt er met ```new Set``` een identieke kopie gemaakt van de resultaat en die wordt weer ```arrayify``` en met de resultaat heb ik met deze onderstaande code de nieuwe likes waarde doorgegeven: 
```js
const change = {
   likes: likeWork
};

```
Dit hele stuk zorgt ervoor dat er data naar MongoDB gepushed wordt, de data is zo gemoduleerd dat als je op een "like" klikt dat er bij MongoDB een extra object bij array komt.

<img width="317" alt="Screenshot 2022-06-23 at 2 02 25 AM" src="https://user-images.githubusercontent.com/94470249/175180395-6d58b1e9-0aa3-4440-a78d-d43ed0c2d964.png">

## Lijst met likes 

<img width="480" alt="Screenshot 2022-06-23 at 2 07 54 AM" src="https://user-images.githubusercontent.com/94470249/175180798-6de7984f-26d4-4f5a-8890-702c74fe77b7.png">

Dit was de 1e iteratie van de logica voor het weergeven van een "Like" lijst. Het idee gaat als volgt: Eerst willen we ervoor zorgen dat de ingelogde gebruiker data kunnen ophalen, vanuit de ingelogde gebruiker een lijst ophalen met een array van de gelikete gebruikers van de ingelogde gebruiker. De opgehaalde array bevat ID's van de gelikete gebruikers, de ID's zijn unieke codes die elke gebruiker krijgt. Vanuit de ID's willen we "matchen" welke ID bij welke gebruiker past en van het resultaat een nieuwe array maken. En als laatst, met de nieuwe array alle gelikete gebruikers weergeven. 

Nadat ik feedback heb gevraagd aan Stefan, zei hij dat het "matching" stukje niet perse nodig was. Het kon op een ander manier opgelost worden. Stefan raadde aan om simpel de gebruikers op te halen met dezelfde ID die in de database is. Dus is matching niet meer nodig. 

```js
const User = require("../models/user");

const userLikes = async (req, res) => {
    const activeAcc = await User.findById(req.user)
    const likes = activeAcc.likes;
    const gebruikers = []
    let oldTradesTitle = "Mijn eigeschappen:";
    const noUsers = "Er zijn geen gebruikers geliked."
    // console.log(likes)
    // console.log(loggedUser)
    // console.log(loggedUser.likes)

    if (likes.length == 0) {

        likes.forEach(like => {
            gebruikers.push(likedUsers(like))
            // console.log(gebruikers)
        })

        async function likedUsers(id) {
            const likedUser = await User.findById(id)
            return likedUser
        }

        Promise.all(gebruikers).then((data) => {
            const users = data;
            res.render("pages/likes", {
                users,
                noUsers,
                activeAcc,
            });
        })
        // Callback functie
        // Render "je hebt nog geen likes" op de pagina
    } else {
        // Mensen ophalen uit likes
        likes.forEach(like => {
            gebruikers.push(likedUsers(like))
            // console.log(gebruikers)
        })

        async function likedUsers(id) {
            const likedUser = await User.findById(id)
            return likedUser
        }

        Promise.all(gebruikers).then((data) => {
            const noUsers = ""
            const users = data;
            res.render("pages/likes", {
                users,
                oldTradesTitle,
                noUsers,
                activeAcc,
            });
        })
        // Render mensen
    }
}
module.exports = userLikes
```

De functie werkt dus nu als volgt: We halen eerst aantal data op vanuit de database. Met ```activeAcc``` halen we de ID op van de ingelogde gebruiker. Met ```likes``` halen we met ```activeAcc``` de likes op (de likes van de ingelogde gebruiker). We gebruiken ```gebruiker``` als een extra lege spot zodat er later data erin gepushed kan worden. Met de opgehaalde data beginnen we eerst met een ```forEach``` loop voor elke ```likes``` (Een array met likes van de ingelogde gebruiker). Deze data verplaatsen we naar "like" en pushen we naar ```gebruikers``` en geven we de naam en data ```likedUsers(like)``` mee. 

Als volgt is er een functie tussen geschreven met de naam ```likedUsers``` die ook de data mee heeft gekregen door ``` gebruikers.push(likedUsers(like))```. De functie zoekt nu naar dezelfde gelikete ID's van de array en de database en ```return``` de waarde terug naar ```likedUsers```.

Met een ```promise``` zorgen we ervoor dat eerst alle taken afgerond zijn met de juiste data, die wordt vervolgens in ```users``` gezet en daarna wordt de pagina gerendered. 


 