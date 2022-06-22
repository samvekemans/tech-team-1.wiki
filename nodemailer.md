# NodeMailer // Stefan

## Wat is NodeMailer

Nodemailer is een module voor Node.js apps gemakkelijk emails te versturen. Ik heb deze module gebruikt met een eigen 'transporter', dit is de host en wat andere informatie over de email. Ik heb nodemailer gebruikt om de geregistreerde gebruiker te verifieren

<!-- [[/images/nodemailer.png|travis]] -->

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

> De email is om de gebruiker te verifieren. Dit leg ik verder uit bij [passport.js]()

---

## Bronnen

-   [NodeMailer](https://nodemailer.com/about/)
-
-
