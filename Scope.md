Scope in JavaScript bepaalt de bereikbaarheid van variabelen.
Dit houdt in dat variabelen binnen een functie bijvoorbeeld niet bereikbaar zijn buiten de functie. 

Je kunt JavaScript scope op twee manieren definiëren. Global & Local.

> JavaScript Scope. (z.d.). W3 Schools. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_scope.asp


## Local
Een variabele die alleen **binnen** een functie bereikt kan worden noemen we local.

```js
// De variabele name kan hier NIET worden bereikt

function myFunction() {
    var name = "Jorn";
    // De variabele name kan alleen hier worden bereikt
}
```

Zo kunnen dezelfde variabelen worden gebruikt in verschillende functies

## Global scope
Een variabele die buiten een functie te bereiken is noemen we global.

```js
var name = "Jorn";

// De variabele name kan hier worden bereikt

function myFunction() {
    // De variabele name kan hier ook worden bereikt
}
```

Omdat we deze variabele via alle scripts en functies kunnen bereiken noemen we dit global scope.


> JavaScript Scope. (z.d.). W3 Schools. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_scope.asp

---

### Resources
W3 Schools legt het erg makkelijk uit:
> JavaScript Scope. (z.d.). W3 Schools. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_scope.asp

Overige raadpleging:
> Difference Between Scope and Context. (z.d.). KEVIN CHISHOLM – BLOG. Geraadpleegd op 9 maart 2021, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

> Rascia, T. (2021, 3 maart). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:%7E:text=Scope%20in%20JavaScript%20refers%20to,declared%20inside%20of%20a%20block

