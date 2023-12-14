# Week 1

## Tekenen

Ik moet natuurlijk best veel tekenen als ik de grot wil maken. Ik heb er voor gekozen dit gewoon in paint te doen. Ik kan de style van de illustraties uit de header die Sanne gemaakt heeft goed namaken zo.

Eenmaal de afbeeldingen gemaakt moet ik ze in de juiste volgorde tonen op de website. Over elkaar dus. 

Zo worden ze ingeladen:

```html
<section>
    <img class="cave-ground" src="/assets/footergrot1.png" alt="">
    <!-- <img class="water-drup" src="/assets/drup.png" alt=""> -->
    <img class="cave-water" src="/assets/footergrot2.png" alt="">
</section>
```

En zo worden ze gestyled:

```css
section {
    margin-top: 10rem;
    margin-bottom: -2rem;
    position: relative;
}

img {
    width: 100%;
    margin: 0;
    padding: 0;
}

.cave-ground {
    position: relative;
    z-index: 9999;
    display: block;
}

.cave-water {
    position: relative;
    z-index: -1;
    margin-top: -200%;
}
```

De waterdruppel is een png'tje dat animeert doormiddel van keyframes:

```css
.water-drup {
    width: 1rem;
    z-index: 100;
    transform: translateY(-90vw);
    margin-left: 30%;
    /* border: 3px solid red; */
    animation: fall 2s ease-in infinite;
}

@keyframes fall {
    0% {
        transform: translateY(-60vw);
    }
    100% {
        transform: translateY(0vw);
    }
}
```

## Manier van code

Ik heb mijn code in een molecule geschreven als component. Er zit geen JavaScript in dus het is heel erg progressieve enhanced. Daarnaast is het super goed schaalbaar omdat het twee zelf gemaakte afbeeldingen zijn die ik over elkaar leg. Ik had dus zelf in de hand hoe breed en lang alles moest zijn zodat ik het responsive kon maken en makkelijk kon implementeren voor mobiel. Er zit daarom ook geen media query in!

Ik heb rekening gehouden met het kleurgebruik van de opdrachtgever.

# Week 2

## Animatie
De animatie zit hem in de muis. Dit is iets wat ik nog nooit eerder heb gedaan dus het is wel een leuke uitdaging. 
Dit is de code die voor de sparkel zorgt:

```javascript
menu.addEventListener('mousemove', createSparkle);
  function createSparkle(event) {
    if (!canSparkle) return;

    const sparkle = document.createElement('div');
    sparkle.classList.add('sparkle');
    sparkle.style.left = `${event.clientX}px`;
    sparkle.style.top = `${event.clientY}px`;
    menu.appendChild(sparkle);
    
    sparkle.addEventListener('animationend', () => {
    sparkle.remove();
    canSparkle = true;
  });

  setTimeout(() => {
    sparkle.remove();
    canSparkle = true;
  }, 500); // Adjust this time to control the delay between sparkles
}
```

Deze code zorgt ervoor dat wanneer je met de muis beweegt binnen het menu-element op een webpagina, er een schitteringseffect ontstaat op de plek waar de muis zich bevindt. Dit wordt bereikt door een event listener toe te voegen aan het menu-element voor het 'mousemove'-event. Telkens wanneer de muis beweegt, wordt de functie createSparkle uitgevoerd.

De functie createSparkle maakt een nieuw HTML-element aan (een div), voegt een CSS-klasse 'sparkle' toe en plaatst dit element op de positie waar de muis zich bevindt binnen het menu. Vervolgens wordt dit element toegevoegd aan het menu.

Het effect van de schittering wordt gemaakt door twee acties:

1. Een event listener wordt toegevoegd aan de schittering (het sparkle-element) die reageert wanneer de CSS-animatie is beëindigd (animationend). Zodra de animatie eindigt, wordt het sparkle-element verwijderd en wordt de mogelijkheid om opnieuw te schitteren ingeschakeld (canSparkle wordt weer true).

2. Na een bepaalde tijd (hier ingesteld op 500 milliseconden met setTimeout), wordt het sparkle-element verwijderd, en de mogelijkheid om opnieuw te schitteren wordt ingeschakeld.

De variabele canSparkle wordt gebruikt om te voorkomen dat meerdere schitteringen tegelijkertijd plaatsvinden voordat de vorige is voltooid.

Je kunt de duur van het schitteringseffect aanpassen door de waarde van 500 in de setTimeout-functie te veranderen naar een andere waarde, om de pauze tussen de schitteringen te vergroten of te verkleinen.

In de CSS staat dan dit:
```css
.sparkle {
  position: absolute;
  width: 1rem;
  height: 1rem;
  background: radial-gradient(circle, #fbf4c3e6 20%, transparent 80%);
  animation: sparkle 10s ease-in-out infinite;
  pointer-events: none;
}
```

Ik had nog nooit gewerkt met `${event.clientX}px` en de dingen die daar bij komen kijken. Ik had dus veel aan [deze instrudites](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientX).