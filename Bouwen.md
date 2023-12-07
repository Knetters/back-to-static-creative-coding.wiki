# Week 1

## Tekenen

Ik moet natuurlijk best veel tekenen als ik de grot wil maken. Ik heb er voor gekozen dit gewoon in paint te doen. Ik kan de style van de illustraties uit de header die Sanne gemaakt heeft goed namaken zo.

Eenmaal de afbeeldingen gemaakt moet ik ze in de juiste volgorde tonen op de website. Over elkaar dus. 

Zo worden ze ingeladen:

```javascript
<section>
    <img class="cave-ground" src="/assets/footergrot1.png" alt="">
    <!-- <img class="water-drup" src="/assets/drup.png" alt=""> -->
    <img class="cave-water" src="/assets/footergrot2.png" alt="">
</section>
```

En zo worden ze gestyled:

```javascript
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