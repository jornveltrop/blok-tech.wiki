## Data sets

Om een groep of reeks data te bewaren in JavaScript gebruik je een _array_.

Deze wordt geschreven als een lijst en bestaat altijd uit twee blok haken en komma's om de waardes onderling te scheiden.

Een voorbeeld:

```
let reeks = [7, 8, 4, 2]
```

Je kunt deze waardes terughalen via hun _index_. De eerste waarden uit een array begint bij index 0, de tweede waarde wordt daarom index 1. Dit heet zero-based counting.

Voorbeeld: 
```
let reeks = [7, 8, 4, 2]
console.log(reeks[2]);
// haalt waarde 4 op
```

> Haverbeke, M. (2018). Eloquent JavaScript: Data Structures: Objects and Arrays. Eloquent JavaScript. https://eloquentjavascript.net/04_data.html

## Properties

In JavaScript kun je niet alleen data kwijt. Je kunt ook _properties_ van deze data binnenhalen.

Voorbeeld: 
```
let reeks = [7, 8, 4, 2, 6, 6, 9]
console.log(naam.length);
// haalt hoeveelheid van reeks op: 7 waardes
```

Dit doe je door een punt **.** of blok haken **[ ]** achter de waarde te zetten. 

Het verschil tussen deze twee is dat blok haken een string is met een eigen gekozen naam. En bij de punt staat de property name vast en kan het geen getal zijn.

> Haverbeke, M. (2018). Eloquent JavaScript: Data Structures: Objects and Arrays. Eloquent JavaScript. https://eloquentjavascript.net/04_data.html

## Methods

Je hebt ook properties die een functie bevatten. Dit worden _Methods_ genoemd.

Voorbeeld:
```
let naam = "Jorn";
console.log(naam.toUpperCase);
// → JORN
```

1.  **.push** = waarde toevoegen in array
2.  **.pop** = laatste waarde binnenhalen en verwijderen uit array 

Een _stack_ houdt in dat er sprake is van een data structuur waarbij er waardes in en uit gehaald kunnen worden in tegengestelde richting. FIFO

A stack, in programming, is a data structure that allows you to push values into it and pop them out again in the opposite order so that the thing that was added last is removed first.

> Haverbeke, M. (2018). Eloquent JavaScript: Data Structures: Objects and Arrays. Eloquent JavaScript. https://eloquentjavascript.net/04_data.html

## Objects

Een object wordt gebruikt om data te groeperen via meerdere properties met een eigen naam. Zo kun je meer data overzichtelijk kwijt, door er een eigen gekozen label aan t hangen: de property.

Voorbeeld:
```
let account = {
    naam: "Jorn",
    leeftijd: 19,
    hobbies: [Coderen, Ontwerpen, filmen]
};
```

Je ziet dat er in een object dan weer een array kan staan. 

Om te kijken welke "labels" (properties dus officieel) er allemaal in een object zitten kun je Object.keysfunctie aanroepen.

Al deze waardes in die properties kun je ook weer ophalen door:
```
console.log(objectNaam.propertieNaam
```

> Haverbeke, M. (2018). Eloquent JavaScript: Data Structures: Objects and Arrays. Eloquent JavaScript. https://eloquentjavascript.net/04_data.html

## Mutability

Waarde in een object van zowel getallen, strings & booleans kunnen niet worden aangeapst via JavaScript.

- **let** wordt gebruikt bij een waarde die veranderd 
- **const** wordt gebruikt voor een waarde die hetzelfde blijft.

Objecten zijn dus een soort const. Je kunt er niet zomaar iets in aanpassen.

> Haverbeke, M. (2018). Eloquent JavaScript: Data Structures: Objects and Arrays. Eloquent JavaScript. https://eloquentjavascript.net/04_data.html