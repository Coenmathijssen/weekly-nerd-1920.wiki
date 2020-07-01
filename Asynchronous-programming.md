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
