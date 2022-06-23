# 🪟 MVC model - Stefan

<p align="center">
  <img width="40%" src="https://user-images.githubusercontent.com/94455025/175179908-56be62bd-6335-43b5-b209-c57c69117629.png" />
</p><br>


## Wat is het MVC model

MVC (Model-View-Controller) is een patroon dat je kan gebruiken om het server.js bestand op een gestructureerd manier leesbaar te maken. Ik heb voor ons groepje dit bestand gestructureerd.

## Hoe hebben wij dit toegepast

Het server.js bestand begon voordat ik begon met het splitsen op 350 regels. Na het structuren van dit bestand stond het nog op 75 regels. Het bestand is nu veel beter leesbaar.

### M - Model

Het model is eigenlijk een userSchema van mongoose, mongoose sluit daarom goed aan op deze structuur. Omdat ik dit bestand ging structureren heb ik ook moeten leren hoe ik een userSchema heb moeten maken, en heb de basis van de user hierin vastgelegd.

het bestand van de model ziet er op het einde als volgt uit:

```javascript
const mongoose = require("mongoose");

const { Schema } = mongoose;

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

const User = mongoose.model("User", userSchema);

module.exports = User;
```

De laatste regel exporteert User, je kan later via User een request doen naar de database.

### V - Views

De views waren er al voordat ik begon met het structureren van het server.js bestand. Deze views zijn pagina's geschreven in ejs en er worden dynamische gegevens naartoe geladen vanuit de controller.

### C - Controller

De controller zorgt ervoor dat de juiste gegevens worden gestuurd naar de views. De controller was oorspronkelijk 1 bestand, maar omdat dit bestand te groot werd heb ik deze controller gesplitst in allemaal andere controllers. Er is nog wel een userController.js bestand dat alle andere controllers samenvoegt. Dit bestand ziet er als volgt uit:

```javascript
const bcrypt = require("bcrypt");
const User = require("../models/user");

// ROUTES
const user_index = (req, res) => {
	res.render("pages/index");
};

const user_users = require("./userUsers");
const user_detail = require("./userDetail");
const user_register = require("./userRegister");
const user_register_zorg = require("./userRegisterZorg");

const user_likes = require("./userLikes");
const user_post = require("./userPost");
const user_postdel = require("./userPostDel");

const user_activate = require("./activateAccount");
const user_profiel = require("./userProfiel");

const user_register_post = require("./userRegisterPost");

const user_login = (req, res) => {
	res.render("pages/login");
};

const user_error = (req, res) => {
	res.render("pages/error");
};

const user_logout = require("./userLogOut");

module.exports = {
	user_index,
	user_detail,
	user_users,
	user_register,
	user_register_zorg,
	user_register_post,
	user_login,
	user_error,
	user_activate,
	user_logout,
	user_profiel,
	user_likes,
	user_post,
	user_postdel,
};
```

Een voorbeeld van een bestand dat wordt gerequired in deze userController ziet er als volgt uit:

```javascript
const User = require("../models/user");

const users = async (req, res) => {
	const activeAcc = await User.findById(req.user);
	const accountType = activeAcc.account;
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

module.exports = users;
```

### R - Router

De router valt niet onder de M,V of C, maar heb je wel nodig wil je het server bestand nog meer opgeruimd hebben. De router is een javascript bestand dat alle routes maakt en een route geeft. Bij het maken van deze route heb je de controller nodig om de route de informatie te geven die het nodig heeft. De userRouter die ik heb gemaakt ziet er als volgt uit:

```javascript
const express = require("express");
const router = express.Router();

const passport = require("passport");
const passportConfig = require("../config/passport-config");

const useController = require("../controllers/userController");
const User = require("../models/user");

const { upload } = require("../config/multer");

const checkLogged = passportConfig.checkAuthenticated;
const checkNotLogged = passportConfig.checkNotAuthenticated;

passportConfig.initialize2(
	passport,
	async (email) =>
		await User.findOne({
			email,
		}),
	(id) => id
);

// Routes
router.get("/", (req, res) => {
	res.redirect("/start");
});

router.get("/start", checkNotLogged, useController.user_index);

router.get("/users/:userId", checkLogged, useController.user_detail);
router.get("/account/verify/:token", useController.user_activate);

router.get("/users", checkLogged, useController.user_users);
router.post("/users", checkLogged, useController.user_post);

router.get("/register", checkNotLogged, useController.user_register);
router.get("/register-zorg", checkNotLogged, useController.user_register_zorg);
router.post(
	"/register",
	checkNotLogged,
	upload.single("pictureUser"),
	useController.user_register_post
);

router.get("/likes", checkLogged, useController.user_likes);
router.post("/likes", checkLogged, useController.user_postdel);

router.get("/login", checkNotLogged, useController.user_login);
router.post("/login", checkNotLogged, passportConfig.login);

router.get("/error", useController.user_error);

router.delete("/logout", useController.user_logout);

router.get("/profiel", checkLogged, useController.user_profiel);

module.exports = router;
```

---

## Bronnen

*  [MVC model](https://developer.mozilla.org/en-US/docs/Glossary/MVC)
*  [Video: MVC model](https://www.youtube.com/watch?v=DUg2SWWK18I)
*  [Video: use MVC with node](https://www.youtube.com/watch?v=dEXQErxl2oI)

