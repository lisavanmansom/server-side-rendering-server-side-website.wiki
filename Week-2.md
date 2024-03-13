# Maandag 11 maart

**Op deze dag was ik ziek hierdoor heb ik minder aan het project kunnen werken**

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
# Dinsdag 12 maart
**Op deze dag was ik ziek hierdoor heb ik minder aan het project kunnen werken**

# Woensdag 13 maart
**Op deze dag was ik ziek hierdoor heb ik minder aan het project kunnen werken**
## Testen
### Kleuranalyse

<img height="200" alt="Scherm­afbeelding 2024-03-13 om 08 46 11" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/5ab6583c-05af-401c-8733-cc8907a4a410">

### HTML-validator

Om het verder te testen heb ik de html-validator gedaan. Als eerste resultaat kreeg ik 33 errors, daar heb ik op dit moment 16 van gemaakt.

<img width="1250" alt="Scherm­afbeelding 2024-03-13 om 09 37 15" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/bcef06f2-9d72-47c6-ac62-e89ee2b9be0b">
<img width="1250" alt="Scherm­afbeelding 2024-03-13 om 09 37 30" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/848ff7b7-ce92-4ab2-8fb3-a0facb176893">

## Bouwen

Verder heb ik woensdag zoveel mogelijk gebouwd, het eindresultaat heb ik in een mockup gezet.

<img width="296" alt="Scherm­afbeelding 2024-03-13 om 15 24 24" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/b7a03561-20c1-472a-91b9-91008308948b">

