## Browsers and HTTP

Om een pagina te laden maakt de browser een request wanneer er een URL is ingevoerd.
Daarvoor sturen ze GET request's.
Als we juist iets willen uploaden naar de server is dat PUT of POST.
Je kunt ook weer iets weghalen uit de server. Dan is het DELETE.

Via een `<form>` is het mogelijk om data naar de server te sturen.

#### GET
Je kunt deze data via GET in de url plaatsen. Daar kun je dan bijvoorbeeld een zoekopdracht voor doen.

#### POST
Je kunt deze data ook via POST sturen naar de body, om deze later wellicht naar de database te sturen.

> (Haverbeke, 2018)

## Fetch
De interface voor het maken van een HTTP request is `fetch`. Fetch laat je informatie zien over de response.

> (Haverbeke, 2018)

## Form fields
Formulieren komen oorspronkelijk van de pre-JavaScript tijd.

Een `<form>` heeft altijd verschillende soorten tags, namelijk:

* Inputs
  ```html
    <input type="file">
  ```

* Select
  ```html
    <select multiple>
    <option value="1">1</option>
    <option value="2">2</option>
    <option value="4">4</option>
    <option value="8">8</option>
    </select>
  ```

* Textarea
  ```html
    <textarea name="message"></textarea>
  ```

> Haverbeke, M. (2018). HTTP and Forms. Eloquent JavaScript. https://eloquentjavascript.net/18_http.html
