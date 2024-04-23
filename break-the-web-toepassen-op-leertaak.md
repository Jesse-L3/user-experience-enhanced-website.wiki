_Hier ga ik hetzelfde doen net als wat we in de deeltaak break the web hebben gedaan_

_Dezekeer doe ik dat in de leertaak en doe ik ook de andere testfases die tom en daan hebben uitgevoerd_


## 1 performance test / internet snelheid



## 2 afbeeldingen

Mijn 2de test is kijken wat er gebeurt als ik de afbeeldingen uitzet op mijn browser

### resultaat

HEt resutaat is dat in de index alles netje op hun plek blijft wanneer de afbeeldingen uit staan. Dat komt omdat ik de img atribuut een vaste width en height heb gegeven die ervoor zorgen dat de plek waar de images komen gereserveerd zijn voor de afbeeldingen. Dat merk je ook wanneer ze gerenderd worden op de pagina

<img width="500px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/aade52ee-d8db-46b3-bdba-29bb759705f9">

<img width="500px" height="270.8px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/89e12896-d99d-4c9a-8999-b80356f41ac8">

## 3 custom font & icons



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

opzich is hier niks anders voor nodig. 
## 7 content/adblocker