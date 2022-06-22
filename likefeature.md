# "Like" feature

De like feature moet een feature voorstellen waarbij je als zorgmedewerker of ouder een persoon kan liken afhankelijk van de gewenste karakteristieken. Hierbij kan de gebruiker mensen toevoegen, weghalen en of inkijken van gebruikers. 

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
