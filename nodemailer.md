# 📧 NodeMailer - Stefan

<p align="center">
  <img width="20%" src="https://user-images.githubusercontent.com/94455025/175180384-cd47af26-af9a-495a-8e2a-9600c43a9565.png" />
</p><br>


## Wat is NodeMailer

Nodemailer is een module voor Node.js apps gemakkelijk emails te versturen. Ik heb deze module gebruikt met een eigen 'transporter', dit is de host en wat andere informatie over de email. Ik heb nodemailer gebruikt om de geregistreerde gebruiker te verifieren

## Config NodeMailer

### Token

Ik heb eerst in het config script voor nodemailer de module 'nodemailer' & 'dotenv' gerequired. Vervolgens heb ik de functie 'sendMail' aangemaakt. Dit is 1 grote functie die makkelijk geexporteerd kan worden. De functie start met het maken van een token. Deze token wordt gemaakt met btoa. Dit is een standaard javascript functie om een string te encrypten. Je kan later Dit ontcijferen met otab.

```javascript
const id = user._id;
const token = btoa(id);
```

> Deze encrypte sting hebben we later nodig om te gebruiker te verifieren.

### Versturen van de email

#### Transporter

Om de email te verzenden heb ik een 'transporter' moeten aanmaken. Ik heb deze transporter gemaakt over de host van 'TransIP'. Dit is de code om de transporter aan te maken:

```javascript
const transporter = nodemailer.createTransport({
	host: "smtp.transip.email",
	port: 465,
	secure: true,
	auth: {
		user: `${process.env.MAIL_ADRESS}`,
		pass: `${process.env.MAIL_PASSWORD}`,
	},
});
```

> Zoals je kan zien heb ik twee variabelen van mijn email adres en wachtwoord. Deze wachtwoorden staan in het .env bestand.

#### mailOptions

Om een mail te versturen moet je ook wat opties meegeven aan de transporter waar de email naar verstuurd moet worden. De mailOptions is een object heeft de properties from, to, subject & html(het bericht zelf). Dit is de code van de mailOptions:

```javascript
const mailOptions = {
	from: `CareForYou <${process.env.MAIL_ADRESS}>`,
	to: `${user.email}`,
	subject: "Activate account",
	html: `
            <h2>Klik op de link om je account te activeren</h2>
            <a href="http://localhost:3000/account/verify/${token}">Account activeren</a>`,
};
```

> Zoals je kan zien worden de variabelen user.email (het email adres van de geregistreerde gebruiker) en token(de token met de btoa functie) meegegeven aan de email.

#### sendMail

Om de email uiteindelijk te verzenden heb je de sendMail functie nodig. Dit is een functie die bij de transporter hoort. Deze functie is er alleen om de mail te verzenden. Deze functie ziet er als volgt uit:

```javascript
transporter.sendMail(mailOptions, (error, info) => {
	if (error) {
		console.log(error);
	} else {
		console.log(`email send${info.response}`);
	}
});
```

### Verifieren

De link in de email stuurt je uiteindelijk door naar een pagina om je account te verifieren. De code uit de userController van de verificatie pagina bestaat uit een functie met een paar error handelers erin. Deze handelers zorgen ervoor dat de pagina, maar 1 keer bezocht kan worden en daarna niet meer. De code van deze controller ziet er als volgt uit:

```javascript
const User = require("../models/user");

const activateAcc = async (req, res) => {
	const { token } = req.params;
	const id = atob(token);

	User.findById(id).exec(async (err, user) => {
		if (user) {
			if (user.verified == "notVerified") {
				try {
					const change = {
						verified: "verified",
					};
					const newUser = await User.findByIdAndUpdate(id, change);
					res.render("pages/verify", {
						newUser,
					});
				} catch (err) {
					res.redirect("/");
				}
			} else if (user.verified == "verified") {
				res.redirect("/");
			}
		} else {
			res.redirect("/");
		}
	});
};

module.exports = activateAcc;
```

Deze functie kijkt naar de token uit de url. Met de atob functie wordt van de encrypte sting weer een normale user id gemaakt. Deze id wordt dan gebruikt om te kijken of de gebruiker als is geverifieerd. Als dit het geval is dan wordt je geredirect naar "/". Mocht er helemaal geen bekend user id uit de url komen dan wordt je ook geredirect naar "/". Mocht de gebruiker nog niet zijn geverifieerd dan wordt de property in de database van "verified" veranderd van "notVerified" naar "verified".

---

## Bronnen

-   [NodeMailer](https://www.npmjs.com/package/nodemailer)
-   [NodeMailer wiki](https://nodemailer.com/about/)
-   [video: NodeMailer](https://www.youtube.com/watch?v=CrdMFZIYoEY)
-   [TransIP instellingen](https://www.transip.nl/knowledgebase/artikel/309-algemene-instellingen-voor-mijn-e-mailadres/)
