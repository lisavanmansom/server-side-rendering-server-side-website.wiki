# Maandag 11 maart

**Op deze dag was ik ziek, hierdoor heb ik minder aan het project kunnen werken.**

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
**Op deze dag was ik ziek, hierdoor heb ik minder aan het project kunnen werken.**

# Woensdag 13 maart
**Op deze dag was ik ziek, hierdoor heb ik minder aan het project kunnen werken.**
## Testen
### Kleuranalyse

Ik heb de voorkomende kleurencombinaties getest op de toegankelijkheidsprincipe. Daaruit kwam het resultaat dat veel elementen niet genoeg contrast hebben om toegankelijk te zijn. Ik heb waar aanpassingen moesten worden gedaan aanpassing aangebracht. 

<img height="200" alt="Scherm­afbeelding 2024-03-13 om 08 46 11" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/5ab6583c-05af-401c-8733-cc8907a4a410">
<img height="200" alt="Scherm­afbeelding 2024-03-13 om 15 44 54" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/01f0a1bc-c663-40cc-b538-764746c14737">
<img height="200" alt="Scherm­afbeelding 2024-03-13 om 15 45 12" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/eaa13ffc-8610-474c-8dca-5cf07ce8428c">
<img height="200" alt="Scherm­afbeelding 2024-03-13 om 15 45 27" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/509e59e3-92b6-41b1-85fc-649952fa0422">
<img height="200" alt="Scherm­afbeelding 2024-03-13 om 15 45 34" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/8273d46e-5cee-4669-bd6e-c57ecf03db59">

### HTML-validator

Om het verder te testen heb ik de html-validator gedaan. Als eerste resultaat kreeg ik 33 errors, daar heb ik op dit moment 16 van gemaakt.

<img width="1250" alt="Scherm­afbeelding 2024-03-13 om 09 37 15" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/bcef06f2-9d72-47c6-ac62-e89ee2b9be0b">
<img width="1250" alt="Scherm­afbeelding 2024-03-13 om 09 37 30" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/848ff7b7-ce92-4ab2-8fb3-a0facb176893">

## Bouwen

Verder heb ik woensdag zoveel mogelijk gebouwd, het eindresultaat heb ik in een mockup gezet.

<img width="296" alt="Scherm­afbeelding 2024-03-13 om 15 24 24" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/b7a03561-20c1-472a-91b9-91008308948b">

## Integreren
### Live zetten

Om de website live te zetten heb ik gebruik gemaakt van [Render](https://render.com/) en ben ik deze stappen doorlopen:

* Klik op new +;
* Kies Web Service;
* Build endeploy from vanuit je Git repository;
* Connect je repository;
* Volg de aangegeven stappen;
* Deploy je website en ga live;
* De website staat nu live;

https://server-side-rendering-server-side-website-zxns.onrender.com

# Donderdag 14 maart
## Testen
### Lighthouse test

<img width="408" alt="Scherm­afbeelding 2024-03-14 om 10 06 32" src="https://github.com/lisavanmansom/server-side-rendering-server-side-website/assets/144007419/ea172ed8-a5a5-45ee-8654-393d2510214d">