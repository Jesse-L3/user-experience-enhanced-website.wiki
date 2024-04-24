Ik heb De afbeeldingen van formaat verander zodat ze meer geoptimized zijn voor mijn website

hier is een voorbeeld hoe ik dat ga verwerken in mijn code. Wat hier gebeurt is is dat als de browser afiv support hij de afbeelding een afiv formaat geeft> Als hij dat niet support geeft hij de afbelding een webp formaat. als hij dat ook niet support dan gaat hij gewoon terug naar het originele formaat

```html
<picture>
<source srcset="foto.avif" type="image/avif">
<source srcset="foto.webp" type="image/webp">
<img src="foto.jpg" alt="" width="512" height="256">
</picture>
```

Hier is alvast het resultaat voor dat ik de nieuwe image formaten in mijn project doe.<br>
<img width="500px" src="https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/cd4c74ba-09a8-4811-b1e1-5bdfe34ebf71">

dit is de test nadat ik alle items een afiv formaat heb kunnen geven<br>

![Schermafbeelding 2024-04-24 135752](https://github.com/J3SS3HVA/user-experience-enhanced-website/assets/144009667/daf112cd-de75-4500-acea-d0187ceacb6f)


### hoe heb ik dit toegepast

Wat hier gebeurt is dat als de browser een bepaald formaat ondersteund zorgt directus ervoor dat de img verander naar het formaat die je op je website wilt hebben. support hij dat dus niet. Dan gaat hij terug naar zijn orginele formaat.

Hier heb ik gevonden hoe je dat doet als je met directus werkt
source:
https://learndirectus.com/image-optimization-in-directus/

```ejs
 <picture>
          <source srcset="https://fdnd-agency.directus.app/assets/<%= book.afbeelding.id %>?&format=avif" type="image/avif">
          <source srcset="https://fdnd-agency.directus.app/assets/<%= book.afbeelding.id %>?&format=webp" type="image/webp" >
          <img src="https://fdnd-agency.directus.app/assets/<%= book.afbeelding.id %>" alt="<%= book.title %> Image" height="<%= book.afbeelding.height %>" width="<%= book.afbeelding.width %>">
</picture>
```