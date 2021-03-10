
## Document structure

Een HTML bestand is eigenlijk niets meer dan geneste blokken in elkaar. Zo komt er structuur in de pagina. Al deze blokken vormen de DOM.

je ziet de structuur al snel ontstaan als je code goed laat inspringen:
```html
<html>
    <head>
        <title>DOM</title>
    </head>

    <body>
        <header>
            <nav></nav>
        </header>
        
        <main>
            <h1>Titel pagina</h1>

            <article>
                <h2>Titel</h2>
                <p>Paragraph</p>
            </article>

            <article>
                <h2>Titel</h2>
                <p>Paragraph</p>
            </article>
        </main>

        <footer>
            <a>linkje</a>
        </footer>
    </body>
</html>
```
Al deze verschillende tags bepalen de structuur van de pagina.

> (Haverbeke, 2018)

## Manipulate with JavaScript

Alles aan de DOM kan worden aangepast zolang de _sandbox_ het toelaat.

Al die elementen kun je los pakken met:
```js
var p = document.querySelector('p') //Pakt alle p-tags

var className = = document.querySelector('.name') //Pakt alle elementen met class 'name'

var idAge = = document.querySelector('#age') //Pakt alle elementen met id 'age'
```

Vervolgens kun je die elementen manipuleren met allerlei opties. Een van deze opties is bijvoorbeeld de tekst binnen het element aan te passen:
```js
var eersteH2 = document.querySelector('h2:first-of-type')

eersteH2.textContent = 'Nieuwe titel';
```

> Haverbeke, M. (2018). The Document Object Model. Eloquent JavaScript. https://eloquentjavascript.net/14_dom.html