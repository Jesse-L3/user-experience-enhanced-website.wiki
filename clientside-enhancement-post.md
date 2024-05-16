`post functie voorkomen dat page herlaad wanneer javascript.`

`code laten zien hoe ik dat heb gedaan.`

`hoe werkt het zonder javacript.`

`ook code laten zien.`

### client-side

Wat ik heb gemaakt is dat wanneer je een item post ook een client side versie heeft. in de code hieronder zorgt hij ervoor dat de page niet refreshed wanneer jee een post actie uitvoert

1. form met de bookmark een let geven
2. de form een submit event geven
3. de submit voert een event handler uit
4. nieuw formdata object wordt toegevoegd. Die form data krijgt een extra parameter met als naam enhanced
5. fetch verzoek word gemaakt aan de url die gespecificeerd word naar het action atribuut van de form
6. Als laats word er gecontroleerd of added=true in de params voor komt. als dat zo is krijgt hij de volgende styling om te laten zien dat het item is toegevoegd

```javascript
 const currentUrl = window.location.href;
 const button = document.querySelector(".add");
 const notification = document.querySelector('.sidebar li:nth-child(2) a');
 const notificationIcon = document.querySelector('.sidebar li:nth-child(2) a i');
 let lijstForm = document.querySelector('.save')

 console.log(lijstForm)

 lijstForm.addEventListener('submit', function(event) {
     let savedItem = new FormData(this)


     savedItem.append('enhanced', true)
     console.log(this.action)
    

     fetch(this.action, {
         method: this.method,

         body: new URLSearchParams(savedItem)
     })
     // Haal de URL op van de huidige pagina
     // Controleer of de URL het "added=true" query parameter bevat
     if (currentUrl.includes("added=true")) {
         // SVG-icoon aanpassen
         notification.classList.add("notification")
         notificationIcon.classList.add("notification")
         const svgIcon = document.querySelector(".bi-bookmark-fill");

         // Verander de fill kleur naar currentColor (wit in dit geval)
         svgIcon.setAttribute("fill", "currentColor");
         event.preventDefault()
     }
 })

// Roep de functie aan zodra de pagina geladen is
```
### server side

Als de de gebruiker javascript aan heeft gebeurt er dit:

1. Als body enhanced heeft. Dan rendert hij het volgende. als dat niet zo is dat redirect ie je naar de pagina instead.

```javascript
app.post('/detail/:id', function(request, response){
     // Er is nog geen afhandeling van POST, redirect naar GET op /
  const id = request.params.id;
  

  // Voeg het bericht toe aan de messages array
  leeslijst[id] = true;
  // console.log(leeslijst)

  // Redirect naar de GET route voor de specifieke persoon met het bijgewerkte bericht
  // '/person/' + id zorgt ervoor dat hij redirect naar waar je de message hebt aangemaakt. 
  if (request.body.enhanced) {
    response.render('/detail/' + id + '?added=true');
  } else {
  response.redirect(303, '/detail/' + id + '?added=true');
  }
});
```

## werkende versie

Heb het voor elkaar gekregen om mijn post functie die items naar de lijst stuurt ook clientside werken te maken

### clientside

vernaderingen:

1. .then is toegevoegd. Als de juiste dingen gefetched zijn dan doet ie met .then het volgende
2. event.preventdefault zat in een if statement. die is nu daaruit weggehaald.
3. ook de if statement zelf is weg dus nu kijkt hij niet of de param added=true is, maar wanneer hij gesubmit is

```javascript
const currentUrl = window.location.href;
const button = document.querySelector(".add");
const notification = document.querySelector('.sidebar li:nth-child(2) a');
const notificationIcon = document.querySelector('.sidebar li:nth-child(2) a i');
let lijstForm = document.querySelector('.save')

console.log(lijstForm)

lijstForm.addEventListener('submit', function(event) {
    let savedItem = new FormData(this)


    savedItem.append('enhanced', true)
    console.log(this.action)
    

    fetch(this.action, {
        method: this.method,
        
        body: new URLSearchParams(savedItem)
    }).then()
    // Haal de URL op van de huidige pagina

        // SVG-icoon aanpassen
        notification.classList.add("notification")
        notificationIcon.classList.add("notification")
        const svgIcon = document.querySelector(".bi-bookmark-fill");

        // Verander de fill kleur naar currentColor (wit in dit geval)
        svgIcon.setAttribute("fill", "currentColor");
        
    
    event.preventDefault()
})
```

### serverside

bij respond.render hebben we /detail/ veranderd naar detail. hiermee renderd hij de detail.ejs op de correcte manier

```javascript
app.post('/detail/:id', function(request, response){
     // Er is nog geen afhandeling van POST, redirect naar GET op /
  const id = request.params.id;
  

  // Voeg het bericht toe aan de messages array
  leeslijst[id] = true;
  // console.log(leeslijst)

  // Redirect naar de GET route voor de specifieke persoon met het bijgewerkte bericht
  // '/person/' + id zorgt ervoor dat hij redirect naar waar je de message hebt aangemaakt. 
  if (request.body.enhanced) {
    response.render('detail', {added:true});
  } else {
  response.redirect(303, '/detail/' + id + '?added=true');
  }
});
```
## werkend naar directus

op dinsdag 14 mei hebben we nog een kleine change gedaan zodat hij post naar de directus api en niet de array die lokaal in de code stond.

dit zijn de nieuwe changes die zijn toegevoegd in de app.post:

1. fetched de apilink + oba_bookmark
2. in de fetch wil ik duidelijk maken dat ik iets wil posten `method: 'POST'`
3. Daarna word met stringify zet de objecten over in een JSON sting die het object item bevat met de waarde   item: request.params.id,
4.  `headers: {`
        `'Content-Type': 'application/json; charset=UTF-8',`
      `},` geeft aan dat de content van de body json is.
5. wanner dat allemaal goed verloopt zorgt `.then` dat alles word uitgevoerd.
```javascript
app.post('/detail/:id', function(request, response){

  const id = request.params.id;

  fetch(`${apiUrl}/oba_bookmarks/` , {
      method: 'POST',
      body: JSON.stringify({
        item: request.params.id,
      }),
      headers: {
        'Content-Type': 'application/json; charset=UTF-8',
      },
    }).then((postResponse) => {
      // Redirect naar de persoon pagina
      if (request.body.enhanced) {
          response.render('detail', {added:true});
        } else {
        response.redirect(303, '/detail/' + id + '?added=true')
    }
  })
});

```