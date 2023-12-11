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

## Tekening
## Animatie