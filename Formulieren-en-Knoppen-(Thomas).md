##Formulieren en Knoppen:

### 📯 Inhoud
* Analyseren
* Ontwerpen
* Bouwen
* Testen 
* Integreren

### 📯 Analyseren
In een groepje hebben we gekeken naar alle elementen op de website van Coding the Curbs. We hebben alles in een document gezet en gesorteerd op categorie. Dit help voor het overzicht en zo krijg je ook een beeld van waar je mee werkt. Ik heb gekozen om de knoppen en de formulieren te doen. Daarvoor heb ik nog eens extra op de website gekeken. Ik wilde graag precies weten hoe het gedrag van de knoppen en de formulieren werkte en ik geloof dat het goed is nagemaakt in het eindresultaat.

### 📯 Ontwerpen
Om eerlijk te zijn hebben we niet heel veel ontworpen. Ik had tijdens de presentatie een goed beeld gekregen van de opmaak van een living styleguide en ik heb wat inspiratie gezocht bij de living styleguide van de decatlon.

Dit is hoe ik het ontworpen heb:

![image](https://user-images.githubusercontent.com/60781257/202399681-62717b9e-cdda-43c3-8153-02099c947a34.png)

Omdat ik mijn deel snel af had zijn de andere in het groepje op mijn ontwerp verder gaan werken.

### 📯 Bouwen
Omdat dit een deeltaak is heb ik het simpel gehouden. De website is goed responsive. Dat komt omdat ik twee float elementen in de css heb toegepast met een eigen breedte. Wanneer het apparaat kleinen dan 1000 pixels is worden de twee float elementen 100 procent breed en vallen ze onder elkaar.

De media query:

```
@media only screen and (max-width: 1000px) {
    .work-container {
        width: 100%;
    }

    .text-container {
        width: 100%;
        padding: 0em;
    }
  }
```
Het mooie is dat de code van de knoppen en de formulieren allemaal op de webpagina's staat. Ik vond het wel lastig om de code goed in de `<pre>` en `<code>` tags te zetten. Voor één regel is het prima maar zodra je meerdere regels hebt die inspringen wordt het lastig. De `<pre>` tags nemen alles heel letterlijk en dus ook de tabjes. Hoe ik dit heb opgelost is doormiddel van lege commentaar blokjes. Er is hoogstwaarschijnlijk een betere manier om dit te doen maar dit was mijn oplossing.

```
<!--			-->.white-btn {
<!--			-->	background-color: white;
<!--			-->	color: #5052c9;
<!--			-->}
```

### 📯 Testen
Ik heb de website op de mobiele versies getest en omdat het ontwerp zo simpel is kan er weinig fout gaan. Zoals ik eerder al zei komen de twee content blokken onder elkaar te vallen wanneer het breakpoint geactiveerd wordt. Ik heb het al even in het stukje van bouwen bescreven maar ik heb een tijdje zitten spelen met de `<pre>` tags. Er zat veel te veel spacing in en dat heb ik opgelost.

### 📯 Integreren
Via GitHub ben ik in mijn eigen bestand gaan werken. Daarna heb ik het met het groepje gecombineerd. Doormiddel van stackoverflow heb ik heel veel informatie over de `<pre>` en `<code>` kunnen vinden. 

## Custom properties