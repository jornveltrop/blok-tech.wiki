Het web ontwikkelt zich niet door een vaste groep die het systeem bepalen. Er worden continu door verschillende browsers functionaliteiten getest. Als deze goed blijken te werken worden deze soms overgenomen en wordt het de standaard. 

## Networks and the Internet
_Since 1950s_

Het verbinden van meerdere computers noemen we een netwerk. Het steeds groter en beter maken van deze netwerken heeft geresulteerd tot _het internet_.

Om deze verbindingen met elkaar te laten werken werden er _network protocollen_ opgezet. Deze geven aan in welk soort "taal" er wordt gecommuniceerd tussen de computers.

Zo heb je protocollen voor het versturen van mail, ontvangen van mail, delen van bestanden, etc.

Het Hypertext Transfer Protocol, ookwel _HTTP_, is voor het ontvangen van stukken informatie. Zoals webpagina's of foto's.

De _Transmission Control Protocol_ (TCP) is gemaakt om via HTTP een connectie makkelijker te leggen.

Een TCP verbinding werkt als volgt: 

Een computer "luistert" naar andere computers die beginnen te "praten". Elke luisteraar heeft een nummer genaamd _port_. Elke computer kan nu via die port een verbinding maken.

> Haverbeke, M. (2018b). JavaScript and the Browser. Eloquent JavaScript. https://eloquentjavascript.net/13_browser.html

## The web
De _World Wide Web_ is een set protocollen met formats zodat er web pagina's ontstaan die we kunnen bezoeken in een browser.

Elk van deze pagina's heeft zijn eigen _Uniform Resource Locater_, ook wel URL.

Voorbeeld:
http://eloquentjavascript.net/13_browser.html

http:// = **protocol** 

eloquentjavascript.net = **server**

13_browser.html = **path**

Deze URL is niets meer dan een versimpelt IP address van random getallen naar onthoudbare tekst.

> Haverbeke, M. (2018b). JavaScript and the Browser. Eloquent JavaScript. https://eloquentjavascript.net/13_browser.html

## HTML
Hypertext Markup Language, ookwel HTML is het bestandstype voor web pagina's.

Ik vergelijk het altijd met een geavanceerd word document.
Zo bestaat het veelal uit tekst. En kun je verschillende tags gebruiken om de verschillende types tekst te structureren. 

HTML begint met <!doctype html>, zodat de browser weet dat we met html code te maken hebben.

HTML is vrij vergevingsgezind. Zo hoef je niet perse closing tags te gebruiken, omdat HTML herkent waar deze ongeveer zit.

> Haverbeke, M. (2018b). JavaScript and the Browser. Eloquent JavaScript. https://eloquentjavascript.net/13_browser.html

## HTML and JavaScript
Om JavaScript te gebruiken in HTML moet je de script-tag gebruiken.
```html
<script>alert("hello!");</script>
```

Je kunt deze script-tag ook een _src_ attribute meegeven. Zo kun je een apart javascript document implementeren in je html.
```html
<script src="script/index.js"></script>
```

> Haverbeke, M. (2018b). JavaScript and the Browser. Eloquent JavaScript. https://eloquentjavascript.net/13_browser.html

## In the sandbox
Op het internet moet je altijd op je hoede blijven. Virussen (andere dan Corona) en hackers liggen altijd op de loer. 

Daarom beperken browsers wat JavaScript kan doen. Zo kan het niet in de bestanden van je computer bekijken.

Deze inperkingen worden sandboxing genoemd. 

Het lastige is om te bepalen in hoeverre applicaties ruimte moeten krijgen, voordat dit teveel gevaar met zich mee brengt.

> Haverbeke, M. (2018b). JavaScript and the Browser. Eloquent JavaScript. https://eloquentjavascript.net/13_browser.html

## Compatibility and the browser wars

In het begin waren browsers bezig de populairste te worden. Met exclusieve features die web pagina's dan gebruikte. 

Dit werd de _Browser war_ genoemd. Deze was niet erg goed voor de toegankelijkheid. De web was een troep vol errors en bugs.

Rond het jaar 2000 kwamen de vier populaire browsers: Firefox, Internet Explorer, Chrome en Safari. Door deze vier serieuze browsers met meer ervaring kwamen er steeds minder errors en werd het web steeds toegankelijker. 

> Haverbeke, M. (2018b). JavaScript and the Browser. Eloquent JavaScript. https://eloquentjavascript.net/13_browser.html