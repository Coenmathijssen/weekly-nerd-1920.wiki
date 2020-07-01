Na deze minor ben ik er al een stuk beter in geworden. Maar toch merk ik dat de meest frustrerende en langdurige fouten in mijn code nog altijd ontstaan vanuit een onderliggend onbegrip: asynchrone code. Sinds het begin van mijn interesse in coderen heb ik hier altijd vluchtig overheen gelezen. Echter merk ik dat asynchrone code een onderwerp is waar je niet omheen kan. Wanneer je werkt met API's, data, moderne code, etc. krijg je vrijwel altijd asynchrone code voor je kiezen. Het is tijd om voor eens en voor altijd een dieper begrip te krijgen in de wereld van asynchrone code.  

## Hoe werkt Javascript
Javascript is een single threaded taal. Dit betekent dat javascript één [call stack](https://developer.mozilla.org/en-US/docs/Glossary/Call_stack) en één memory-heap heeft. Dit is anders dan andere programmeertalen die wel multi threaded is, zoals java en c#. 

Dit betekent dat javascript taken één voor één kan uitvoeren. Als je bijvoorbeeld een javascript bestand hebt met 

```javascript
functie1() { console.log('hi')} 
functie1() { console.log('hallo')} 

// Hi 
// Hallo
```

Hierbij komt functie1 hoger op de call stack omdat deze eerder wordt gelezen. Wanneer functie 1 is uitgevoerd, kan functie 2 pas worden uitgevoerd. Vandaar dat er eerst `hi` verschijnt, dan `hallo`.

Deze synchrone werkwijze kan af en toe niet in het voordeel werken. Een goed voorbeeld hierbij is een window alert functie zoals 

`alert('this message will popup in your browser')`

Een alert functie wacht totdat jij als gebruiker het hebt weggeklikt. Dit betekent dat al je code op 'pauze' staat en je niet met de pagina kan interacteren, totdat deze functie is gestopt. 

### Maar hoe kan javascript dan überhaupt asynchroon werken?
Daar moeten we de javascript engine (V8, Spidermonkey, JavaScriptCore, etc.) voor bedanken. Deze hebben namelijk een Web API ingebouwd, waarmee taken in de achtergrond kunnen lopen. De call stack herkent functies voor de Web API en geeft deze aan de browser. Wanneer deze taak af is gerond door de browser, wordt deze weer teruggegeven onderaan de callstack. Javascript gebruikt hier onderwater programmeertalen als C++ voor om deze taken af te ronden. Een voorbeeld:

```javascript
console.log("first")
setTimeout(() => {
    console.log("second")
}, 1000)
console.log("third")
```

en welke volgorde krijgen we terug?

```javascript
// first
// third
// undefined
// second
```

Dit komt omdat `console.log('first')` als eerste op de stack verschijnt, dus deze wordt geprint. Daarna ziet de engine de setTimeOut. Deze wordt niet door Javascript afgehandeld en wordt dus gepushed naar de WebAPI. Vervolgens gaat de stack door naar de volgende, welke `console.log('three')` is. Daarna vraagt javascript of  de `setTimeOut` al klaar is en vuurt deze af. Aangezien deze nog niet klaar is, returnt deze eerst undefined. Daarna is het wel klaar en kan de callback gemaakt worden, waardoor `console.log('second')` wordt geprint.

## De verschillende manieren van asynchrone code schrijven
Tegenwoordig heb je 3 verschillende manieren om asynchroon code te schrijven in javascript:
- Callbacks
- Promises
- Async await

Ik ga deze allen behandelen in dit artikel.

## Callbacks
`Callbacks` zijn functies die gebruikt worden om aan te geven wanneer de `calling instance` klaar is met zijn code afvuren en het resultaat beschikbaar is. Als een functie bijvoorbeeld heel lang bezig is. Kun je pas de volgende functie (met het resultaat) afvuren via de callback als de eerste functie klaar is. Zo voorkom je dat javascript daar eerst lang op moet gaan wachten. Een voorbeeld is altijd beter dan een uitleg, dus voila:

```javascript
function add(a, b, callback){
  const sum = a + b;
  callback(sum);
}

add(2, 3, (sum) => {
  console.log('sum',sum); //sum 5
})
```

Eerst wordt dus 2 en 3 bij elkaar opgeteld. Wanneer dat gedaan is en het resultaat 5 is berekend, wordt de callback functie aangeroepen. Hierbij kunnen we het totaal loggen, omdat deze nu beschikbaar is. **Een callback is eigenlijk niets meer dan een functie als parameter in een andere functie**. 

Een ander voorbeeld:

```javascript
const getTodo = callback => {
    setTimeout(() => {
       callback ({ text: 'Complete Code Example' })
    }, 2000)
}
getTodo(todo => {
    console.log(todo.text)
})
console.log("This is the first output")

// This is the first output
// Complete code example
```

Methodes zoals `array.filter`, `array.map` en `array.reduce` maken allemaal gebruik van callback functies.

Het grote probleem met deze callback functies is als er meerdere 'gechained' moeten worden. En laat dit nou heel vaak het geval zijn met complexe javascript. In dat geval wacht een callback, op een callback, op een callback, etc. Dit wordt ook wel de `callback hell` genoemd. Het werkt wel, maar is super onoverzichtelijk en moeilijk te debuggen. Een voorbeeld van hoe dat eruit komt te zien:

```javascript
getData(function(a){
    getMoreData(a, function(b){
        getMoreData(b, function(c){ 
            getMoreData(c, function(d){ 
                getMoreData(d, function(e){ 
                    ...dit kan nog veel dieper gaan
                })
            })
        })
    })
})
```

Gelukkig is er met ES6 iets nieuws gekomen wat ik nu ga behandelen.

## Promises
Javascript heeft sinds 2015 promises geïntroduceerd. Dit is een native javascript feature die het schrijven en lezen van asynchrone code een stuk makkelijker en leesbaarder maakt.

Een promise is het beste uit te leggen via een anekdote uit de echte wereld. Stel je voor dat je weer een kind bent. Jouw moeder belooft dat ze een nieuwe spelcomputer geeft volgende week. Nu kunnen er twee dingen gebeuren: zij kan je volgende week inderdaad een nieuwe spelcomputer geven, maar ze kan het ook niet doen (omdat je een streek hebt uitgehaald). Dit is een `promise` (belofte). Er zijn drie states bij een promise

1. `Pending`: je weet nog niet of je die nieuwe spelcomputer krijgt.
2. `Fulfilled`: ze komt d'r belofte na en je krijgt een nieuwe.
3. `Rejected`: door omstandigheden krijg je toch geen nieuwe.

En als we dit verhaal converteren naar javascript:

```javascript
let isMomHappy = true

// Promise
const willIGetNewConsole = new Promise(
    (resolve, reject) => { 
        if (isMomHappy) {
            const console = {
                brand: 'playstation',
                color: 'black'
            };
            resolve(console);
        } else {
            const reason = new Error('streek uitgehaald');
            reject(reason);
        }

    }
)
```

Een promise aanmaken heeft dus de volgende syntax:

`new Promise(function (resolve, reject) { ... } );`

Nu we dit hebben staan kun je er mee gaan praten. We kunnen dus een functie vragen zoals `askMom`, waarbij we de vraag van `willIGetNewPhone` kunnen stellen. Ondertussen kunnen we verder gaan met spelen (asynchroon). Wanneer er een antwoord terug is, kunnen we dit weer gebruiken. Terwijl we daar niet de hele dag op zitten te wachten. Als mam happy is, dan krijgen we het object van de console terug, anders de reden waarom ze het niet heeft gekocht.

```javascript
const willIGetNewConsole = ... 

// call our promise
const askMom = function () {
    willIGetNewConsole
        .then(fulfilled => {
            // yay, you got a new console
            console.log(fulfilled);
             // output: { brand: 'playstation', color: 'black' }
        })
        .catch(error => {
            console.log(error.message);
             // output: 'streek uitgehaald'
        });
};

askMom();
```

Je kan deze promises ook `chainen`. Stel je voor dat als je de playstation krijgt, dat je het dan wil laten zien aan je vrienden. Daar hebben we dan de volgende promise voor gemaakt:

```javascript
const showOff = function (console) {
    const message = `hey friend, I have a new ${console.color} ${console.brand} console!`

    return Promise.resolve(message);
}
```

Nu we de showOff afspraak hebben gemaakt, kunnen we deze uitvoeren als mam daadwerkelijk een nieuwe console heeft gekocht. Dit ziet er binnen javascript dan zo uit:

```javascript
const askMom = function () {
  console.log('before asking Mom')
  willIGetNewConsole
    .then(showOff)
    .then(fulfilled => {
      console.log(fulfilled) // Hey friend, I have a new black playstation console.
    }) 
    .catch(error => console.log(error.message)) // streek uitgehaald
  console.log('after asking mom')
}
askMom()
```

Doordat de promises asynchroon werken, zijn de console.log's misschien anders dan verwacht. Het uitsloven zit in de promise en is dus asynchroon. Deze wordt dus als laatste uitgevoerd. De volgorde van de logs is:

1. `// before asking Mom`
2. `// after asking mom`
3. `// Hey friend, I have a new black playstation console`

## Async Await
Met ES7 is ook `async await` en `try` en `catch` geïntroduceerd, welke het nog leesbaarder maakt. Het `async` keyword wordt gebruikt om aan te geven dat een functie wordt afgevuurd die asynchrone code uitvoert, gebaseerd op een promise. `await` geeft aan dat er op een functie gewacht moet worden voordat er verder mee gewerkt kan worden. We moeten dus wachten op de promise met await. Dus om het vorige voorbeeld nu met deze ES7 syntax te herschrijven:

```javascript
// ES7: volledige voorbeeld
const isMomHappy = true

// Promise
const willIGetNewConsole = new Promise((resolve, reject) => {
  if (isMomHappy) {
    const console = {
      brand: 'playstation',
      color: 'black'
    };
    resolve(console);
  } else {
    const reason = new Error('streek uitgehaald')
    reject(reason)
  }
})

// 2nd promise
async function showOff(console) {
  return new Promise(
    (resolve, reject) => {
      const message = `hey friend, I have a new ${console.color} ${console.brand} console!`
      resolve(message)
    }
  )
}

// Onze promise wordt afgevuurd in async await stijl
async function askMom() {
  try {
    console.log('before asking Mom')

    let phone = await willIGetNewConsole
    let message = await showOff(console)

    console.log(message)
    console.log('after asking mom')
  }
  catch (error) {
    console.log(error.message)
  }
}

// async await het hier ook
(async () => {
    await askMom()
})()
```

De `try` en `catch` blokken gebruik je om eventuele errors af te halen die gebeuren bij het oplossen van de `willIGetNewConsole` en `showOff` promises. That's it!

## Bronnen
- _Barbour, B. (2019, 3 juni). If Javascript Is Single Threaded, How Is It Asynchronous? Geraadpleegd op 27 juni 2020, van https://dev.to/steelvoltage/if-javascript-is-single-threaded-how-is-it-asynchronous-56gd_ <br>
- _Eschweiler, S. (2019, 31 januari). Async Programming With JavaScript — Callbacks, Promises and Async / Await. Geraadpleegd op 27 juni 2020, van https://medium.com/codingthesmartway-com-blog/async-programming-with-javascript-callbacks-promises-and-async-await-980e3f144185_ <br>
- _Reddy, A. (2019, 22 november). Asynchronous Programming in Javascript. Geraadpleegd op 27 juni 2020, van https://dev.to/reddyaravind178/asynchronous-programming-in-javascript-5gpf_ <br>
- _Yeen, J. (2016, 1 december). JavaScript Promises for Dummies. Geraadpleegd op 27 juni 2020, van https://scotch.io/tutorials/javascript-promises-for-dummies_