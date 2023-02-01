## Inhoud

***
1. Intro
2. Analyseren
3. Ontwerpen
4. Bouwen
5. Testen
6. Integreren

## Intro 

***
Het doel van het project was om 10 animatie toe te voegen aan de verschillende knoppen. In deze oefening experimenteerde ik met verschillende ui-events met mouse events. Waarmee de afhandeling doormiddel van javascript werd geregeld. 


👁 ## Analyseren

***

Ik heb als aller eerst uitgezocht welke event listeners er allemaal waren. Ik heb research gedaan via een link die ik van de docent heb gekregen. Hier uit is een lijst gekomen en vanuit daar ben ik gaan werken en was de opdracht helder.


📝 ## Ontwerpen

***

Voor mij was java script nog redelijk nieuw. Vandaar ben ik eerst uit gaan denken wat voor verschillende animaties ik wil. Hierbij heb ik 10 schetsen getekend voor de animaties. Daarna heb ik uitgekozen welke animatie er reageert op welke event listener.

🏗 ## Bouwen

***

Het bouwen was naar mijn mening leuk. Het was interessant om te zien wat voor mogelijkheden je allemaal kan behalen met javascript. Ook vond ik het leuk om te zien dat je pagina een stuk levendiger wordt. 

Mijn interacties hebben vrijwel allemaal dezelfde bouw:

### Javascript

`// ========================
// user knop Animation 
// ========================
let fliphAnimation = document.querySelector('#user')

fliphAnimation.addEventListener('dblclick', flipAnimationHandler)
fliphAnimation.addEventListener('animationend', flipAnimationHandler)

function flipAnimationHandler () {
  fliphAnimation.classList.toggle('flip')
}`

### CSS

`
.flip {
  animation-name: flip;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: 2.2s;
  animation-iteration-count: 1;
}

@keyframes flip {
  0% {
    transform: scale(1, 1) translateY(0) ;
  }
  10% {
    transform: scale(1.1, 0.9) translateY(0);
  }
  30% {
    transform: scale(0.9, 1.1) translateY(-5rem) rotate(60deg);
  }
  35%{
    transform: scale(0.9, 1.1) translateY(-5rem) rotate(130deg);

  }
  40%{
    transform: scale(0.9, 1.1) translateY(-5rem) rotate(190deg);

  }
  45%{
    transform: scale(0.9, 1.1) translateY(-5rem) rotate(250deg);

  }
  50%{
    transform: scale(0.9, 1.1) translateY(-5rem) rotate(310deg);

  }
  57% {
    transform: scale(1, 1) translateY(-0.5rem) rotate(360deg);
  }
  64% {
    transform: scale(1, 1) translateY(0) rotate(360deg);
  }
  100% {
    transform: scale(1, 1) translateY(0) rotate(360deg);
  }
}`


Ook heb ik aan de hand van CSS elke interactie een andere kleur gegeven. Deze selectoren heb ik gekoppeld aan de bij behorende knoppen in html. Door ze de juiste class te geven.

`/* hover */
.hover {
  background-color: rgb(255, 0, 0);
  color: white;
}

/* click */
.click {
  background-color: rgba(15, 240, 15, 0.715);
  color: white;
}

/* dbclick */
.dbclick {
  background-color: darkblue;
  color: white;
}`