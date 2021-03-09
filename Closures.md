Een closure in JavaScript geeft toegang tot de scope van de functie waar de desbetreffende functie in genest zit. 

Closures zijn de `../` onder de JavaScript zeg ik maar altijd. Ze zorgen ervoor dat je variabelen kunt blijven gebruiken uit een functie die een level hoger zit dan de functie waar je je variabele aanroept. Omdat deze niet alleen in zijn eigen local scope koekeloert, maar ook in de **_outer function scope_**.

Om het wat duidelijker te maken, een voorbeeld:
```js
// global scope
var waarde = 10;

function level(a){
  return function(b){
    return function(c){
      // outer functions scope
      return function(d){
        // local scope
        return a + b + c + d + waarde;
      }
    }
  }
}

console.log(level(1)(2)(3)(4)); // log 20
```
Dit is een extreme vorm van closures (closure scope chain) waarbij er veel functies genest worden, waardoor je goed kunt ziet hoe _diep_ die variabele kan reiken.

Maar dit werkt dus ook bij een enkele functie nest:

```js
function outer() {

  var name = 'Jorn';

  function displayName() {
    alert(name); //Haalt variabele uit scope van bovenliggende geneste functie 
  }

  displayName();
}

outer();
```

---

### Resources

>Closures - JavaScript | MDN. (2021, 19 februari). Developer Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures