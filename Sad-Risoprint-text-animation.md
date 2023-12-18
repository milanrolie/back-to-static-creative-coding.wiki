## Sad Risoprint text animation
<img width="1045" alt="image" src="https://github.com/milanrolie/back-to-static-creative-coding/assets/112857190/d0613e17-b653-4940-be13-25afa80617f5">


### Het idee 
Ik heb onderzoek gedaan naar Risoprint, dit is een print stijl waar ze gebruik maken van natuurlijke producten om oude printtechnieken na te bootsen in een modern jasje. Hierdoor krijg je een interessante print stijl waarbij veel kleuren overlappen en je als je goed kijkt allemaal puntjes ziet op het papier. 

Hier wilde ik op verder borduren door mijn website zo veel mogelijk op papier te laten lijken.

### Schetsen

Mijn schets bestaat uit het zoeken van inspiratie om vervolgens aan de slag te gaan met code om de structuur van papier te realiseren. Hierbij heb ik met variabelen lopen spelen tot ik tevreden was met de structuur en blend mode van de titel.

<img width="505" alt="image" src="https://github.com/milanrolie/back-to-static-creative-coding/assets/112857190/fcbef2a8-e892-4c20-a055-f0efbde323e9">


### Code
In de codevoorbeelden hieronder is te zien hoe ik mijn experimenten heb uitgevoerd met variabelen.

```css

.paper-texture {
    position: absolute;

    /* creative coding presentatie */
    mix-blend-mode: multiply;

    top: 0;
    left: 0;
    height: 100vh;
    width: 100%;

    /* creative coding presentatie */
    background-size: 50%;
    opacity: .6;
    background-image: url("https://img.freepik.com/free-photo/sky-with-lot-noise_1253-150.jpg?w=2000&t=st=1701972373~exp=1701972973~hmac=b2570a18bee7dad20b335771d8938f2ce4bbefad691c1f6fd1c00b14473a3f1d");
  }
```

```css
  .triangles {
    position: absolute;
    top: 0;
    left: 0;
    height: 100%;
    width: 100%;

    /* creative coding presentatie */
    --size: 5px;
    background-image: conic-gradient(
      #fff 90deg,
      rgb(0, 0, 0) 0 136deg,
      #fff 0 313deg,
      #000 0
    );
    background-size: var(--size) var(--size);
    opacity: 0.3;
  }
```



