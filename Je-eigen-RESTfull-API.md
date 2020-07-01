Ik heb in deze minor nu al zeer regelmatig met API's gewerkt. Tot nu  toe ben ik alleen maar de ontvanger geweest van deze API. Inmiddels heb ik goed door wat je ermee kan en hoe je het kan gebruiken. Maar nu heb ik nog geen idee hoe je zelf zo'n API kan ontwikkelen. Ik dacht dat dit heel lastig was, maar toen ik hoorde van klasgenoten dat het eigenlijk best te doen is, ben ik erin gaan duiken. Ook kan ik mij voorstellen dat deze skill absoluut geen overbodige luxe is in het werkveld. Daarom lijkt dit mij een goed moment om hier in te duiken. Lees mee hoe je een RESTful API creëert in Node.js!

## Wat is een RESTful API?
REST is een afkorting voor _Representational State Transfer_. Glashelder nu toch? Nee, vind ik ook niet. Kort door de bocht is het een manier voor twee verschillende computer systemen om met elkaar te communiceren. Dit gaat over HTTP, wat op hetzelfde neerkomt als computers die met een server communiceren om data (bijvoorbeeld een webpagina) te verkrijgen en een aanvraag te versturen. Data uitwisseling is de kern van het web, dus dit is ook één van de belangrijkste fundamentals. Een API is slechts één van de vele mogelijkheden om data uit te wisselen. Maar voor front-end developers misschien wel de belangrijkste.

## Wat hebben we hiervoor nodig?
- [node.js](https://nodejs.org/): een asynchrone event-driven runtime voor Javascript. Ik ga er voor het gemak vanuit dat je dit als developer kent. Het is een server taal die loopt op javascript.
- [express](https://expressjs.com/): het populairste npm pakketje die als middleware geldt om op een makkelijke manier een server op te zetten. Ook wordt Express vaak gebruikt bij het optuigen van een API.

## Aan de slag
### NPM en Express opzetten
Eerst moeten we een mapje ergens op onze computer aanmaken waar onze bestanden in komen te staan. De locatie hiervan maakt niet zoveel uit. Het is het van belang dat node en npm al op je computer is geïnstalleerd). Vervolgens

1. Sleep het gecreëerde mapje naar je terminal en open deze hiern
1. Typ `npm init` in je console 
2. Volg het installatie proces van npm, je kunt ook overal op enter drukken om de defaults aan te houden.
3. Nu kun je `npm install express body-parser morgan express-router fs  --save` typen om alle nodige npm pakketjes te installeren in de map

Body-parser gaan we gebruiken zodat Express JSON kan lezen. Morgan om te loggen of alles goed gaat. Express-router om alle verschillende url's af te vangen. Fs om data aan te passen (aangezien we nu geen database gaan gebruiken).

### De basis van de server opzetten
Vervolgens kunnen we wat code schrijven om alle geïnstalleerde pakketjes te initiëren en een basic express server op te zetten. De node_env staat nu op `development`, maar mag naar `productie` wanneer deze live staat. Hierbij is het handig om al deze waardes in een [dotenv](https://www.npmjs.com/package/dotenv) bestand te zetten, zodat niemand deze kan bekijken.

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const logger = require('morgan');
const path = require('path');
const app = express();

const PORT = process.env.PORT || 3000;
const NODE_ENV = process.env.NODE_ENV || 'development';

app.set('port', PORT)
app.set('env', NODE_ENV)

app.use(logger('tiny'))
app.use(bodyParser.json())

app.use('/', require(path.join(__dirname, 'routes')))

app.use((req, res, next) => {
  const err = new Error(`${req.method} ${req.url} Not Found`)
  err.status = 404
  next(err)
})

app.use((err, req, res, next) => {
  console.error(err)
  res.status(err.status || 500)
  res.json({
    error: {
      message: err.message,
    },
  })
})

app.listen(PORT, () => {
  console.log(
    `Express Server started on Port ${app.get(
      'port'
    )} | Environment : ${app.get('env')}`
  )
})
```
We hebben nu een basic server draaien!

## Uitleg over de API
Wanneer de API in productie gaat, is het zeer aan te raden om versies aan te brengen in de endpoints. Zo kan je nieuwe versies aanbrengen, terwijl je ondersteuning blijft behouden voor oudere versies. Voor nu gebruiken we `https://www.mijnapi.com` als placeholder. Dit moet in de productie veranderen naar de domeinnaam.

## Manieren van communiceren met de API
Via de API kan je verschillende acties uitvoeren met de data:

- GET - Hierbij kan je data opvragen en uitlezen.
- POST - Hierbij kan je nieuwe data aanmaken.
- PUT - Hiermee kun je data aanpassen.
- DELETE - Hiermee kun je data verwijderen.

Laten we voor dit voorbeeld een API maken over Pokemons. We gaan de stats uitlezen, opslaan, aanpassen en verwijderen van Pokemons. Onze conceptuele endpoint wordt dan

`https://www.mijnapi.com/api/v1/stats/001`

Dit is dus versie 1 van de api. Waarbij we de stats zien van Pokemon 001. Elke Pokemon heeft dan een aantal statistieken:

- Een id
- Gewonnen duels
- Verloren duels
- Totale damage

Voor nu slaan we de data op in een JSON file. Wanneer we het hebben over een real-world API, dan is het (vrijwel) noodzakelijk om een database zoals MongoDB te gebruiken.

## De JSON met data

```javascript
[
	{
		"id": 001,
		"wins": 10,
		"losses": 3,
		"damage": 7
	},
	{
		"id": 002,
		"wins": 1,
		"losses": 10,
		"damage": 2
	},
	{
		"id": 003,
		"wins": 5,
		"losses": 1,
		"damage": 14
	},
	{
		"id": 004,
		"wins": 6,
		"losses": 2,
		"damage": 2
	},
	{
		"id": 005,
		"wins": 14,
		"losses": 26,
		"damage": 28
	}
]
```

## De GET methode - een Pokemon ophalen
Vervolgens schrijven we wat javascript wanneer een endpoint van de API met de id van een Pokemon wordt bezocht, wij door de JSON heen gaan zoeken of er een Pokemon bestaat met deze Id. Als dat het geval is, sturen we dit JSON object terug naar de gebruiker. Wanneer we geen Pokemon met dezelfde id vinden, sturen we een 404 terug. Het is gewrapped in een `try` `catch` statement, omdat het parsen van een JSON een asynchrone taak moet zijn. Ook wil je sowieso alles wat met data bewerken / ophalen te maken heeft asynchroon laten verlopen, omdat het best even kan duren.

```javascript
const express = require('express')
const fs = require('fs')
const path = require('path')

const router = express.Router()

const getStats = async (req, res, next) => {
  try {
    const data = fs.readFileSync(path.join(__dirname, './stats.json'))
    const stats = JSON.parse(data)
    const pokemonStats = stats.find(pokemon => pokemon.id === Number(req.params.id))
    if (!pokemonStats) {
      const err = new Error('pokemon stats not found')
      err.status = 404
      throw err
    }
    res.json(pokemonStats)
  } catch (e) {
    next(e)
  }
}

router
  .route('/api/v1/stats/:id')
  .get(getStats)

module.exports = router
```

## De POST methode - een Pokemon creëeren
Nu gaan we wat javascript schrijven om het aanmaken van een nieuwe Pokemon af te vangen. Hierbij halen we de data uit de input velden die worden meegestuurd in het formulier met een POST request. Deze data is dan hier beschikbaar en kunnen we bijschrijven in onze API met data. We gebruiken `JSON.stringify` omdat we data altijd moeten opslaan als een String. Dit is de dus de hele tijd een wisselwerking tussen een javascript object en een String.

```javascript
const createStats = async (req, res, next) => {
  try {
    const data = fs.readFileSync(statsFilePath)
    const stats = JSON.parse(data)
    const newStats = {
      id: req.body.id,
      wins: req.body.wins,
      losses: req.body.losses,
      damage: req.body.damage,
    }
    stats.push(newStats)
    fs.writeFileSync(statsFilePath, JSON.stringify(stats))
    res.status(201).json(newStats)
  } catch (e) {
    next(e)
  }
}

router
  .route('/api/v1/stats')
  .post(createStats)
```

## De PUT methode - het updaten van een Pokemon
Als ener laatste willen we een Pokemon kunnen updaten. Dit doen we door een formulier te maken met een PUT methode. Vervolgens halen we de data weer uit de input velden met req.body. We kijken of de id overeenkomt met een Pokemon uit de database en passen vervolgens van dit object de data aan. Die schrijven we dan weer bij in de JSON data.

```javascript
const updateStats = async (req, res, next) => {
  try {
    const data = fs.readFileSync(statsFilePath)
    const stats = JSON.parse(data)
    const pokemonStats = stats.find(pokemon => pokemon.id === Number(req.params.id))
    if (!pokemonStats) {
      const err = new Error('pokemon stats not found')
      err.status = 404
      throw err
    }
    const newStatsData = {
      id: req.body.id,
      wins: req.body.wins,
      losses: req.body.losses,
      points_scored: req.body.points_scored,
    }
    const newStats = stats.map(pokemon => {
      if (pokemon.id === Number(req.params.id)) {
        return newStatsData
      } else {
        return pokemon
      }
    })
    fs.writeFileSync(statsFilePath, JSON.stringify(newStats))
    res.status(200).json(newStatsData)
  } catch (e) {
    next(e)
  }
}

router
  .route('/api/v1/stats/:id')
  .get(getStats)
  .put(updateStats);
``` 

## De DELETE methode - een Pokemon deleten
Hierbij maken we wederom een formulier aan maar nu met de DELETE method. Vervolgens kijken we of de id uit de input overeen komt met iets uit de data, om vervolgens de gevonden Pokemon uit de JSON te halen.

```javascript
const deleteStats = async (req, res, next) => {
  try {
    const data = fs.readFileSync(statsFilePath)
    const stats = JSON.parse(data)
    const pokemonStats = stats.find(pokemon => pokemon.id === Number(req.params.id))
    if (!pokemonStats) {
      const err = new Error('pokemon stats not found')
      err.status = 404
      throw err
    }
    const newStats = stats.map(pokemon => {
      if (pokemon.id === Number(req.params.id)) {
        return null
      } else {
        return pokemon
      }
    })
    .filter(pokemon => pokemon !== null)
    fs.writeFileSync(statsFilePath, JSON.stringify(newStats))
    res.status(200).end()
  } catch (e) {
    next(e)
  }
}

router
  .route('/api/v1/stats/:id')
  .get(getStats)
  .put(updateStats)
  .delete(deleteStats)
```

## Deployen
Onze API is nu klaar en functioneel! Veel simpeler dan ik had gedacht eigenlijk. Nu is het nog zaak om hem op Heroku te deployen om het echt functioneel te krijgen. Hiervoor doe je het volgende:
Deploy website on Heroku:

1. Ga naar https://www.heroku.com/ en log in (of creëer account)
2. Creëer een nieuwe app
3. Connect de Git repo met je Heroku. Zet de code eerst op Github als je dat nog niet hebt gedaan
4. Run de installatie commands in je terminal (staat op Heroku uitgelegd).

Nu is de API werkend en wel!

## Bronnen 
- _Buckler, C. (2020, 17 juni). What Is a REST API? — SitePoint. Geraadpleegd op 30 juni 2020, van https://www.sitepoint.com/developers-rest-api/_ <br>
- _Bugler, C. (2020, 5 februari). RESTful API design with Node.js | Hacker Noon. Geraadpleegd op 30 juni 2020, van https://hackernoon.com/restful-api-design-with-node-js-26ccf66eab09_ <br>
- _Bliss, A. (2020, 15 juni). How to Build a RESTful API in Node.js (with Express.js). Geraadpleegd op 30 juni 2020, van https://rapidapi.com/blog/nodejs-express-rest-api-example/_