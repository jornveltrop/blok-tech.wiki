Context in JavaScript is de waarde van het keyword `this`. 

`this` refereert dan weer naar het object wat op dat moment wordt uitgevoerd.

De waarde van `this`, context dus, hangt dan ook af van het object waar de functie mee bezig is.

Je kunt `this` dus als het ware vullen wanneer je wil met het relevante object.

```js
const naamObject = {
  element: 13,
  func: function() {
    return this.element;
  },
};

console.log(naamObject.func());
// De waarde 13 
```

Maar wat kun je nou met `this`? Een goed voorbeeld hiervan is tekst veranderen. 
```js
const headerText = document.querySelector('#headerText');

headerText.addEventListener('click', function(){
  this.textContent = "Ik ben nu de tekst van headerText";
})
```

Hier wordt duidelijk dat `this` een shortcut is, in dit geval naar het recent aangeklikte object.

---

### Resources

> Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context). Towards Data Science. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

> Witkowski, M. (2020, 16 januari). The many faces of this in javascript. Pragmatists. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e

> Difference Between Scope and Context. (z.d.). KEVIN CHISHOLM – BLOG. Geraadpleegd op 9 maart 2021, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/