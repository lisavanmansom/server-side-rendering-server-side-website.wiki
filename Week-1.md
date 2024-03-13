# Maandag 4 maart
## Analyseren
### Userstory

Het is de bedoeling om een website te maken waar de eindgebruikers in staat zijn om content van de methode af te kunnen spelen en die de onderzoekers in staat stelt om data te verzamelen om vanuit daar de progressie van de methode te kunnen analyseren.

De gebruiker van TuMi Mundo wil dat het mogelijk is om hun kind tweetalig op te voeden doormiddel van de methodes af te spelen en de progressie te kunnen volgen van hun kind.

### Briefing

**Vragen**
* Wat waarom hoe
* Wat voor website:
* informatie over de app, de methode, het bedrijf etc
* web app waar ouders ongeveer hetzelfde kunnen doen als in de app, data bekijken / analyseren
* Elementen uit de Figma hergebruiken?
* Sitemap van de website. Homepage? Overview pagina?
* Moet er data aangepast kunnen worden? Zo ja, wat voor data?
* Zijn er componenten die we moeten gebruiken/hergebruiken die niet aangepast hoeven te worden. (Klaar gemaakte componenten die we kunnen gebruiken bijvoorbeeld footers of navigatie systemen)?
* Wat is de belangrijkste data die moet worden weergeven/ aangepast? (.JSON FILE)
* Worden de illustraties van bijvoorbeeld de muis aangeleverd of kunnen we die uit de Figma halen?
* Waar moeten we beginnen?
* Wat is de deadline?
* App die werkt die we kunnen bekijken om animaties te kunnen hergebruiken? Of zijn er al gemaakte animaties, zoals hover on button of illustratie animaties.

### Debriefing

TuMi Mundo contactgegevens

Adresgegevens: [Plantage Kerklaan 22II, 1018 TB Amsterdam](https://www.google.com/maps/place//data=!4m2!3m1!1s0x47c6099882412ba5:0xeea7ad0d9697b461?sa=X&ved=2ahUKEwiL8JWSpdqEAxWk1wIHHReKAi4Q4kB6BAg3EAA) 
Contactpersonen: Roy & Jaap ( [jaapvanwoudenberg@gmail.com](mailto:jaapvanboudenberg@gmail.com))
Projectduur: 4 maart 2024 t/m 14 maart 2024

Achtergrondinformatie

TuMi Mundo heeft een app die ouders helpt met het tweetalig opvoeden van hun kind op basis van wetenschappelijk onderzoek. 
De data die ouders hier in zetten kan ook gebruikt worden voor dit onderzoek (met toestemming), waardoor de methode continu onderzocht en geüpdatet kan worden. 
Uit diverse onderzoeken blijkt dat het tweetalig opvoeden van kinderen grote voordelen met zich meebrengt. Daarom simuleert deze applicatie een tweetalige opvoeding.
De focus ligt op het klankbehoud, het leren en horen van woorden en grammatica. De verhalen zijn ontworpen op basis van die klanken zodat dit makkelijker wordt voor kinderen om deze te leren en te behouden.
Aan de hand van smartphone en tablet applicaties wil TuMi Mundo de ouders en hun kind begeleiden in het leggen van een basis voor de ontwikkeling van zowel zijn moedertaal alsmede een tweede vreemde taal. Deze applicatie zal aansluiten op de verschillende fases in de ontwikkeling van de taalvaardigheid van het kind. Daarbij zal de geboden content afgestemd zijn op de vatbaarheid voor taal bij het kind tijdens deze fases.

Opdrachtomschrijving

Een responsive website bouwen waar kinderen van 0-4 jaar audioverhalen kunnen luisteren als ondersteuning voor het ontwikkelen van een tweede taal naast hun moedertaal. Dit valt allemaal binnen een account waar de ouders toezicht op hebben. De audioverhalen en gegevens, zoals de titels en de tekst, zullen wij ophalen vanuit de database. Voor dit project is het de bedoeling dat wij ons richten op kinderen van 0-1 jaar, de focus bij deze kinderen ligt op het blootstellen van bepaalde/unieke klanken binnen de taal die zij willen leren, zodat zij deze klanken op jonge leeftijd meekrijgen.

Doelstelling
Meer aandacht voor het inzetten van tweetalige opvoeding als ontwikkelings- of leermethode voor baby’s of zeer jonge kinderen.

Oplevering
Op 14 maart leveren wij individueel de eerste versie van een responsive website op, waar kinderen audio verhalen kunnen luisteren (evt. binnen een playlist) onder toezicht van een ouder. De website zullen wij bouwen volgens het gegeven design uit het figma bestand.

Randvoorwaarden
We maken gebruik van Node.js, Express & EJS en zullen onze web applicatie baseren op het aangeleverde figma design.

Doelgroep
De doelgroep zijn ouders die hun kinderen (0-4 jaar) tweetalig willen opvoeden.

Met vriendelijke groet,

Team TuMi Mundo, 
HvA Frontend Design and Development

### Debriefing antwoord

### Teamcanvas

<img width="500" alt="Scherm­afbeelding 2024-03-04 om 13 24 36" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/38541678-c912-420a-9363-c02b65ad66a7">

### Data-contentmodel

<img width="400" alt="Scherm­afbeelding 2024-03-04 om 13 29 15" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/0e47986c-b697-4475-bcb2-5156273dff17">

### Bronnen
* [Prototype design TuMi Mundo](https://www.figma.com/file/RDlD4etdXBvcOW9AAqueBz/TuMiMundo_FDND_Prototype?type=design&node-id=0-1&mode=design&t=NvjIgXrZ2n4fxpY1-0);
* [Voorbereiding briefing/debriefing](https://docs.google.com/document/d/1kPqwzdUCnDaqtGKmX5LsXkloFjhpzYPqu5Hwubnlc3I/edit);
* [Opdrachtomschrijving](https://github.com/fdnd-agency/tumi-mundo).

# Dinsdag 5 maart
## Ontwerpen
### Breakdown schets

<img width="500" alt="Scherm­afbeelding 2024-03-05 om 11 21 55" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/cc032bce-38d0-46b1-b494-48cc59c9ce81">

## Bouwen
### Loop

```
<% if (stories && stories.length > 0) { %>
    <ul>
      <% stories.forEach(story => { %>
        <li><img id="storyImage" src="<%= story.image %>.jpg" 
          onerror="this.onerror=null;this.src='Placeholder-1.png';">
            <h3><%= story.title %></h3>
            <p><%= story.summary %></p>
        </li>
      <% }) %>
    </ul>
  <% } else { %>
    <p>No stories available.</p>
  <% } %>
```

### Root

```
:root {
  /* colourpalette */
  /*--------b---w------ */
  --white: #F5FAFF;
  --black: #0A0806;

  /*--------bg---gradient------ */
  --bg-method: background: rgb(20,33,81); background: linear-gradient(0deg, rgba(20,33,81,1) 0%, rgba(71,24,113,1) 100%);
  --bg-statistics: background: rgb(27,112,112); background: linear-gradient(0deg, rgba(27,112,112,1) 0%, rgba(33,155,155,1) 100%);
  --bg-testing: background: rgb(27,61,112); background: linear-gradient(0deg, rgba(27,61,112,1) 0%, rgba(33,89,155,1) 100%);
  --bg-profile: background: rgb(180,87,81); background: linear-gradient(0deg, rgba(180,87,81,1) 0%, rgba(240,119,93,1) 100%);


  /*--------menubuttons---colours------ */
  --menu-1-1: #3F92B6;
  --menu-1-2: #3D7A95;

  --menu-2-1: #599AE7;
  --menu-2-2: #4D7EB7;

  --menu-3-1: #954BE2;
  --menu-3-2: #451ACF;

  --menu-4-1: #06A192;
  --menu-4-2: #078377;

  --menu-5-1: #FD8C73;
  --menu-5-2: #EA775E;

  /*--------menubuttons---colours------ */
  --method-1: #1CB854;
  --method-2: #37C6AB;
  --method-3: #059CC0;
  --method-4: #FF8C59;
  --method-5: #FFA02E;
}
```
# Woensdag 6 maart
## Ontwerpen
### UML Diagram

Op woensdag ben ik begonnen met schetsen van een UML Diagram, hier staat mijn Node-code van de routes, welke data wordt geladen en doorgegeven, hierdoor is het duidelijk hoe de server-side code werkt. 

[UML Diagram instructions](https://github.com/fdnd-task/server-side-rendering-uml-diagram/blob/main/docs/INSTRUCTIONS.md)

<img width="600" alt="Scherm­afbeelding 2024-03-06 om 12 39 25" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/14bfdd38-79ab-4f09-9892-13f2d9b8c0f7">


**Deze opdracht is done als:**

* Er is een UML Diagram uitgewerkt met logica / structuur van je Node-code;
* Het UML Diagram toont pseudo-code die nodig is voor het laden van databen/of het posten van data en renderen van HTML;
* Het UML Diagram is gedocumenteerd in de Wiki van de leertaak.

# donderdag 7 maart
## Bouwen
### Server routes aanpassing

```
app.get('/lessons', function(request, response) {
  Promise.all([
  fetchJson('https://fdnd-agency.directus.app/items/tm_story'),
  fetchJson('https://fdnd-agency.directus.app/items/tm_language'),
  fetchJson('https://fdnd-agency.directus.app/items/tm_playlist'),
  fetchJson('https://fdnd-agency.directus.app/items/tm_audio')]).then(([storyData, languageData, playlistData, audioData]) => {
    response.render('lessons', {stories: storyData.data, 
      language: languageData.data,
      playlist: playlistData.data,
      audio: audioData.data})
  });
})
```

### Data inladen

```
  <ul><% playlist.forEach(playlist => { %>
    <li><a>
        <figure>
            <img src="https://fdnd-agency.directus.app/assets/<%= playlist.image %>" 
            onerror="this.onerror=null;this.src='Placeholder-1.png';" alt="playlist">

        <figcaption><%= playlist.title %></figcaption></figure>

        <button aria-label="play">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#F3A22A"/>
          <rect width="16.8" height="16.8" transform="translate(3.59961 3.6001)" fill="#F3A22A"/>
          <path d="M17.0874 13.0614C17.7817 12.5242 17.7817 11.476 17.0874 10.9387C14.9891 9.31514 12.6461 8.03543 10.146 7.14749L9.68929 6.98528C8.8155 6.67494 7.89254 7.26613 7.77425 8.16812C7.44374 10.6883 7.44374 13.3119 7.77425 15.832C7.89254 16.734 8.8155 17.3252 9.68929 17.0148L10.146 16.8526C12.6461 15.9647 14.9891 14.685 17.0874 13.0614Z" fill="white"/>
        </svg></button>

      <p>31 min. 55sec</p>

      </a></li><% }) %>
```

## Testen
### Lighthouse test
<img width="400" alt="Scherm­afbeelding 2024-03-07 om 13 53 14" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/73bc270c-d261-4c3a-ad3a-46647387f7f4">

# Vrijdag 8 maart
## Testen
### Code-design review

Fallback is netjes dat je daar al aan hebt gedacht, bij language-img, story-img en met "stories not available". Ook handig dat je via een Active aangeeft in de navigatie waar je bent.

Bij de onderstaande code klopt er nog iets niet, hier kan je nog naar kijken:
```
app.get('/lessons/:id', function(request, response){
  fetchJson('https://fdnd-agency.directus.app/items/tm_story?filter={"id":' + request.params.id + '}').then((storyData) => {
    response.render('lessons', {stories: storyData.data})
  });
})
```

# Maandag 11 maart
## Bouwen
### Navigatie werkend maken met Javascript

Op maandag begon ik met de navigatie werkend te maken, eerst heb ik css-classes aangemaakt en daarna heb ik die werkend gemaakt met Javascript.

**CSS**

```
/* Javascript classes aanpassingen */
.nav-active {
  position: absolute; top: 0; right: 0; left: 0;

  transition: all 0.3s ease-in-out;
  -webkit-transition: all 0.3s ease-in-out;
}

.navigatie {
  position: absolute; top: -1000px; right: 0; left: 0;
  
  transition: all 0.3s ease-in-out;
  -webkit-transition: all 0.3s ease-in-out;
}

.hamburger.active-bar .bar:nth-child(2){
  opacity: 0;
}

.hamburger.active-bar .bar:nth-child(1){
  transform: translateY(13px) rotate(45deg);
  background-color: var(--black);
}

.hamburger.active-bar .bar:nth-child(3){
  transform: translateY(-9px) rotate(-45deg);
  background-color: var(--black);
}

.hamburger.active-bar {
  background-color: var(--white);
}
```

**Javascript**

```
let hamburger = document.querySelector('.hamburger')
let navMenu = document.querySelector('.navigatie')

hamburger.addEventListener("click", () => { 
 navMenu.classList.toggle('nav-active');
 navMenu.classList.toggle('navigatie');
 hamburger.classList.toggle('active-bar');

});

```

# Woensdag 13 maart
## Testen
### Kleuranalyse

<img height="200" alt="Scherm­afbeelding 2024-03-13 om 08 46 11" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/5ab6583c-05af-401c-8733-cc8907a4a410">

### HTML-validator

Om het verder te testen heb ik de html-validator gedaan. Als eerste resultaat kreeg ik 33 errors, daar heb ik op dit moment 16 van gemaakt.

<img width="1250" alt="Scherm­afbeelding 2024-03-13 om 09 37 15" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/bcef06f2-9d72-47c6-ac62-e89ee2b9be0b">
<img width="1250" alt="Scherm­afbeelding 2024-03-13 om 09 37 30" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/848ff7b7-ce92-4ab2-8fb3-a0facb176893">

