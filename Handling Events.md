## Event handlers
Een event handler luistert naar events van de gebruiker. Bijvoorbeeld clicks met de muis, scrollen, keys, etc.

> (Haverbeke, 2018)

## Events and DOM nodes
Browsers luisteren naar deze input. Wij kunnen een specifieke input opvangen met Event listener. 

Deze event listeners checken alleen de input op het element wat wordt meegegeven:
```js
const starUnfilled = document.querySelector('.profile header ul a:first-of-type');

starUnfilled.addEventListener('click', toggleFavorite);
```

Je kunt meerdere Event listeners op een element plaatsen.
Je kunt deze met removeEventListener ook weghalen.

> (Haverbeke, 2018)

## Event objects
Binnen het object wat aangesproken wordt met de Event Listener zit nog meer informatie over die input. Zo kun je checken welke knop is ingedrukt.

> (Haverbeke, 2018)

## Propagation
Een Event Handler kan de `stopPropagation` methode starten. Dit zorgt ervoor dat komende Event Handlers geen event meer binnen krijgen.

> (Haverbeke, 2018)

## Default actions
Veel input van de gebruiker wordt al gebruikt in de browser. Om te navigeren, scrollen of tekst te selecteren. 

Event handlers zitten daarom meestal voor deze standaard actions.

Soms wil je juist dat zo'n standaard action niet gebeurt. Je kan dan `preventDefault` gebruiken. Om dan vervolgens je eigen Event listener eraan te hangen.

> Haverbeke, M. (2018). Handling Events. Eloquent JavaScript. https://eloquentjavascript.net/15_event.html
