# Inloggen met passport.js - Stefan

<p align="center">
  <img width="20%" src="https://user-images.githubusercontent.com/94455025/175180253-7307d6b1-0e2b-4dda-8566-058288271774.png" />
</p><br>

## Wat is Passport.js

Passport.js is een authentication middleware voor Node.js. Ik heb passport.js gebruikt om te kunnen inloggen.

<!-- [[/images/passport.png|passport]] -->

## Config Passport.js

Dit config bestand bestaat uit 3 delen. Alle delen hebben ze een eigen taak. Om al deze delen te laten werken heb je zes dependencies nodig, dit zijn:

-   Passport
-   Passport-local
-   Method-override
-   Express-session
-   Express-flash
-   Bcrypt

### Inizialize

Het eerste gedeelte van de config is het inizializen van de gebruiker. Dit is een best grote functie waar eerst wordt gecheckt of het ingevulde email adres in de database staat. Als dit het geval is dan wordt het wachtwoord met bcrypt vergeleken. Komt dit wachtwoord overeen dan worden de functies serialize en deserialize gestart en ingelogt. Mocht er een ingevulde gegeven niet kloppen dan wordt er een error messega gemaakt en via express-flash getoont.

```javascript
function initialize2(passport, getEmail, GetId) {
	const authenticateUser2 = async (email, password, done) => {
		const user = await getEmail(email);
		if (user == null) {
			return done(null, false, {
				message: "Geen gebruikers gevonden",
			});
		}
		try {
			if (await bcrypt.compare(password, user.hashedPassword)) {
				if (user.verified == "notVerified") {
					return done(null, false, {
						message:
							"Kijk in je mailbox, en verifieer de gebruiker",
					});
				}
				if (user.verified == "verified") {
					return done(null, user);
				}
			} else {
				return done(null, false, {
					message: "Fout wachtwoord",
				});
			}
		} catch (e) {
			return done(e);
		}
	};

	passport.use(
		new LocalStrategy(
			{
				usernameField: "email",
			},
			authenticateUser2
		)
	);
	passport.serializeUser((user, done) => {
		done(null, user._id.toString());
	});
	passport.deserializeUser((id, done) => done(null, GetId(id)));
}
```

### Login functie

Om de functie te starten moet er in de router van route een functie staan die de passport functie aanspreekt. Deze functie ziet er als volgt uit:

```javascript
const login = passport.authenticate("local", {
	successRedirect: "/",
	failureRedirect: "/login",
	session: true,
	failureFlash: true,
});
```

Naast het starten van de authenticate functie geeft het ook aan naar welke redirect er moet worden gegaan als er ingelogt is of juist niet. Daarnaast wordt er ook een sessie aangemaakt als er is ingelogd en worden de messages uit de initialize getoont door de failureFalsh. De server.js heeft ook een aantal regels in de middleware staan om passport te laten werken. Deze regels zijn van boven naar beneden: Het gebruiken van flash, zodat de errormessage zichtbaar is. Het maken van de properties van de sessie. Het initializen van passport. En tot slot het gebruiken van de sessie. Deze code ziet er als volgt uit:

```javascript
app.use(flash());
app.use(
	session({
		secret: "secret",
		saveUninitialized: false,
		resave: false,
	})
);

app.use(passport.initialize());
app.use(passport.session());
```

### checkAuthenticated & checkNotAuthenticated

Dit zijn twee functies die erg veel op elkaar lijken. Ze doen ook bijna hetzelfde. Allebei de functies checken of er is ingelogd, en reageert hier anders op. De checkAuth functie redirect je naar login als je nog niet bent ingelogd en komt op een pagina waar je ingelogd voor moet zijn. De checkNotAuth functie redirect je naar /users als ze als zijn ingelogd en naar bijvoorbeeld de inlog pagina toe willen. De code van deze functies ziet er als volgt uit:

```javascript
function checkAuthenticated(req, res, next) {
	if (req.isAuthenticated()) {
		return next();
	}

	res.redirect("/login");
}

function checkNotAuthenticated(req, res, next) {
	if (req.isAuthenticated()) {
		return res.redirect("/users");
	}
	next();
}
```

> Al deze functies worden vervolgens naar de router geexporteerd. Daar worden de functies op de juiste plaats gebruikt.

### Uitloggen

Tot slot is de laatste functie die te maken heeft met passport het uitloggen. Om te kunnen uitloggen heb je de node_module 'method-override' nodig, omdat je niet een delete request kan doen vanuit een form. Een logout knop zal wel een delete request moeten hebben. De functie die ik heb geschreven om uit te loggen staat in userLogOut en ziet er als volgt uit:

```javascript
const logOut = (req, res, next) => {
	req.logout((err) => {
		if (err) {
			return next(err);
		}
		res.redirect("/");
	});
};

module.exports = logOut;
```

Om deze functie op de juiste manier aangesproken te krijgen moet je volgende regel in de middleware van server.js zetten

```javascript
app.use(methodOverride("_method"));
```

Tot slot moet je het formulier posten naar een andere route dan normaal, dit zier er namelijk als volgt uit:

```javascript
<form action="/logout?_method=DELETE" method="POST">
	<button type="submit">Log out →</button>
</form>
```

Omdat de action een method heeft van delete overschrijft dit de method="POST".

---

## Bronnen

-   [Passport.js](https://www.passportjs.org/)
-   [Passport.js wiki](https://www.passportjs.org/tutorials/password/)
-   [Passport.js guide](https://www.javacodegeeks.com/2021/09/local-authentication-using-passport-in-node-js.html)
-   [Bcrypt](https://www.npmjs.com/package/bcrypt)
-   [Passport-local](https://www.npmjs.com/package/passport-local)
-   [Method-override](https://www.npmjs.com/package/method-override)
-   [Express-flash](https://www.npmjs.com/package/express-flash)
-   [Express-session](https://www.npmjs.com/package/express-session)
-   [Passport.js tutorial](https://www.youtube.com/watch?v=-RCnNyD0L-s)
