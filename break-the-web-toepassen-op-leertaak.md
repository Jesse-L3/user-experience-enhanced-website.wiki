_Hier ga ik hetzelfde doen net als wat we in de deeltaak break the web hebben gedaan_

_Dezekeer doe ik dat in de leertaak en doe ik ook de andere testfases die tom en daan hebben uitgevoerd_

`test 1 en 3 nog maken`


## 1 performance test / internet snelheid

**Desktop**<br>
<img width="500px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/cd5fecd3-b247-4c50-875c-106e0b778b53">

**Mobile**<br>
Bij de mobile test is de score veel lager omdat de lcp niet goed presteerd en vrij groot is. hieronder vind je ook hoe je dat kan oplossen<br>
<img width="500px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/cd4c74ba-09a8-4811-b1e1-5bdfe34ebf71">

**Algemene problemen**<br>
<img width="500px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/469186c4-ca62-46b8-a35f-606dc19a1e01">

### oplossingen

1. properly size images: betekent dat de afbeeldingen op je website groter zijn dan noodzakelijk, wat zorgt voor extra laadtijd en hoger dataverbruik voor de gebruiker

**oplossing**

haal de width en height van de api voor minder dat gebruik. Hier is een voorbeeld hoe krijn dat binnen een image element heeft gedaan `width="<%= pizza.image.width %>" height="<%= pizza.image.height %>`

2. Serve images in next-gen formats: Hier mee willen ze duidelijker maken om gebruik te maken van moderne img formaten omdat die meer geoptimaliseert zijn 

**mijn oplossing**



```html
<picture>
         <source srcset="https://fdnd-agency.directus.app/assets/<%= book.afbeelding.id %>?&format=avif" type="image/avif">
         <source srcset="https://fdnd-agency.directus.app/assets/<%= book.afbeelding.id %>?&format=webp" type="image/webp">
         <img src="https://fdnd-agency.directus.app/assets/<%= book.afbeelding.id %>" alt="<%= book.title %> Image" height="<%= book.afbeelding.height %>" width="<%= book.afbeelding.width %>">
</picture>
```

3. Largest Contentful paint element: Lcp for shot. lcp is het grootste element wat ingeladen word in een website. de grootste image heeft een totale render tijd van 4,150 ms

**oplossing**

Om dit recht te zetten kan je eigelijk hetzelfde doen als de 2 oplossingen daarboven. Zorg ervoor dat de size uit de api komt en geef het een moderne formaat

4. enable text compression: dit betekent dat de tekst op je website niet wordt gecomprimeerd tijdens het verzenden over het netwerk, wat kan leiden tot langere laadtijden en hoger dataverbruik voor gebruikers

**oplossing**

Om dit te fixen kun je Bijvoorbeeld een tol gebruiken dat gzip heet. Gzip is een compressie methode die  de text bestanden van html css en javascript comprimeren.

voor node kan je het met deze command instaleren: `npm install compression`

zet dit ergens boven in je server.js zodat Gzip werkend word<br>
`const compression = require('compression');`

`app.use(compression());`

5. Eliminate render-blocking resources

Bepaalde 1st en 3rd party rescource blokeren de first paint van de website waardoor de pagina slomer laad.

**oplossing**

Zorg ervoor dat javascript, css en inline code ge deferd word zodat de belangrijkste code als eerst geladen word.

boxicons is iets wat ik gelinked heb aan mijn project om icons in te laden dat is de grootste oorkzaak waarom de page iets slomer is. 

## 2 afbeeldingen

Mijn 2de test is kijken wat er gebeurt als ik de afbeeldingen uitzet op mijn browser

### resultaat

HEt resutaat is dat in de index alles netje op hun plek blijft wanneer de afbeeldingen uit staan. Dat komt omdat ik de img atribuut een vaste width en height heb gegeven die ervoor zorgen dat de plek waar de images komen gereserveerd zijn voor de afbeeldingen. Dat merk je ook wanneer ze gerenderd worden op de pagina

<img width="500px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/aade52ee-d8db-46b3-bdba-29bb759705f9">

<img width="500px" height="270.8px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/89e12896-d99d-4c9a-8999-b80356f41ac8">

## 3 custom font & icons

voor deze test test ik wat er gebeurt wanneer er geen icons zijn en hoe het eruit ziet zonder custom font

## 4 kleur en kleuren blindheid
Voor deze test ga ik kijken wat er gebeurt als ik de kleuren disable op mijn webpage sinds alle kleuren werken op custom properties.(is alles nog leesbaar is alles nog overzichtelijk. en doet alles het nog zonder kleur). Niet elke browser support namelijk custom properties.

### resultaat
Over het algemeen is de hele webpagina prima te volgen. alles staat netjes op zijn plek, en alles is ook leesbaar
<img width="500px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/f6cfa42c-7f67-40f9-a775-13485ed373d1">

**probleem**

De info artcile en de navbar hebben geen achtergrond meer en overlappen bepaalde dingen waardoor het niet leesbaar word

<img width="500px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/c30e6271-5436-4a59-b551-8c1a086a2fc6">

**oplossing**

geef dat element een inline styling met de kleur die je nodig hebt `<article class="item-info" style="background-color: white;">`

Of gebruik de hex code van die color die je nodig hebt bij het element in de css

## kleurenblind

Nu ik alle kleuren weer terug heb gezet ben ik gaan kijken hoe de pagina eruit ziet als je kleurenblind bent. Daarvoor maak ik gebruik van de extensie [ColorBlindly](https://chromewebstore.google.com/detail/colorblindly/floniaahmccleoclneebhhmnjgdfijgg). Colorblindly heeft ongeveer 8 verschillende kleurenblindheid filters.

### resultaat

Hier zie je 1 van de kleuren filters die ze hebben. Protanopia is dat mensen de kleur rood niet zien. Hier heb ik ook een screenshot van gemaakt omdat rood de enige vellen kleur is die mijn website heeft dus ik was dar vooral benieuwd naar hoe dat eruit ziet voor iemand die geen rood ziet.

Hier is hoe dat eruit ziet. over het algemeen is alles nog leesbaar en makkelijk te volgen. dit geld ook voor de andere kleurenblindheid filters.
![Schermafbeelding 2024-04-23 121532](https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/3affc115-61ad-468d-b6a9-1db5a496ec8a)

### conclusie 

als het gaat om kleuren is de webpagina heel toegankelijk op 2 kleine dingetjes hier en daar.

## 5 muis & trackpad

Voor deze test mag ik dus geen muis of trackpad gebruiken (trackpad is wat een laptop meestal heeft onder zijn toetsenbord)
Om te kijken hoe goed ik de website kan bedienen zonder deze 2 dingen heb ik de tap knop nodig om door mijn website heen te gaan.

### resultaat

De website kan ik zeker goed besturen zonder muis en trackpad. voor dit heb ik de tab knop gebruikt om langs alles heen te gaan en enter om iets te selecteren. Het enige nadeel is dat als je 1 keer te ver klikt dat je heel veel moet tabben om weer naar de plek te komen waar je wilt zijn.

## 6 Javascript disabled

Hier kijk ik wat er gebeurt wanneer javascript uitstaat. Ik ga hierbij waarnemen wat nog wel en wat niet meer doet.

### resultaat.

met de javascript dingen die ik heb gemaakt zijn dit de volgende dingen die niet meer werken. Ook vertel ik hierbij of daarvoor een oplossing is of niet.

**1. bookmark notifaction werkt niet** 

als je een item toevoegd aan de lijst krijg je een glowing effect bij de link in de navbar die je naar de leeslijst brengt, zonder javascript word alleen de bookmark icoontje gevuld met de kleur van zijn stroke.

**oplossing**

op zich is hier niks anders voor nodig. Mogelijk nog text onder de bookmark icoon zetten om te laten zien waar het na toe gaat zal een goeie oplossing zijn

**2. sidebar klapt niet uit**

De sidebar heeft een client side functie waarmee je hem open en dicht kan klappen. dat werkt zonder Javascript niet.

**oplossing**

je kan wel nog op die icoontje klikken die je vervolgens naar een andere pagina sturen. misschien kan ik net als de bookmark button een klein stukje text eronder zetten waardoor de gebruiker weet waar je naartoe kan gaan.

**3. info menu in detailpagina werkt niet**

voor mobiel heb ik de article block een soort van uitklap menu gemaakt omdat hij samen met het plaatje van het item niet op 1 scherm past.

Zonder javascript gaat hij niet meer maar boven en naar onder

**oplossing**

Om dit te fixen kan ik ervoor zorgen dat als javascript uit staat de position van de article te veranderen zodat ik naar beneden kan scrollen en de informatie toch nog kan zien. Maar sinds de info button alleen voor mobile is betwijfel ik of dat nodig is sinds je javascript niet uit kan zetten op mobiel.

**4. darkmode button**

Het laatste wat mij opviel is dat de dark theme knop het niet meer doet.

**Oplossing**

Hier hoef ik niet echt wat voor te doen sinds darkmode optional is. Die button is niet iets van een checkbox. Als dat zo was kan ik met bepaalde css selectors dat recht zetten


## 7 content/adblocker

voor deze test gebruik ik youtube omdat mijn website geen advertenties heeft. De extensie die ik gebruik is Ublock origin

#### ressultaat

**adblocker uit**
![Schermafbeelding 2024-04-23 205346](https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/efbc4973-48cd-464c-96a9-e40279d14c2f)

**adblocker aan**
![Schermafbeelding 2024-04-23 205709](https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/d11965d6-b1cf-421e-be46-4ce8c9c16adc)


Wat mij opvalt als adblocker aan staat is dus dat alle ads weggaan en dat normale videos of andere elementen die plek overnemen zodat er geen onnodige empty space tusse 2 elementen zitten. Dit zorgt er ook voor dat de website netjes blijft