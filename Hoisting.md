Hoisting houdt in dat JavaScript de declaratie van variabelen bovenaan plaatst. Dit doet JavaScript tijdens de creation phase van de execution context.

Dat is goed te zien in het volgende voorbeeld:
```js
console.log(counter); // undefined
var counter = 1;
```
De console geeft nu aan dat de variabele undefined is, omdat JavaScript de volgende **Hoisting** doet:

```js
var counter; //Declaratie naar boven gehaald

console.log(counter); // undefined
counter = 1;
console.log(counter); // 1
```

Hoisting is dus handig, omdat het nu een error voorkomt. Dit zie je goed bij de `let` variabele, deze doet namelijk niet aan hoisting.

```js
console.log(counter);
let counter = 1;

"ReferenceError: Cannot access 'counter' before initialization
```
Hier zie je de error die ontstaat, omdat de `let` variabele eerder gebruikt wordt, dan gedefinieerd.

### Function hoisting
Ook functions doen aan hoisting. Deze functie geeft geen error namelijk, omdat de hoisting de functie naar boven haalt.

Voor creation phase:

```js
let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);

function add(a, b){
return a + b;
}
```

Na de creation phase: 

```js
function add(a, b){ //function is naarboven gehaald
    return a + b;
}

let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);
```

---

### Resources

> JavaScript Hoisting Explained By Examples. (2020, 30 april). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/

> JavaScript Hoisting. (z.d.). W3schools. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_hoisting.asp