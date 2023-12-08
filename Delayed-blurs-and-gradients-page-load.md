## Delayed blurs and gradients page load
<img width="968" alt="image" src="https://github.com/milanrolie/back-to-static-creative-coding/assets/112857190/fb21506d-e974-4267-bebe-91fafca6548d">


### Het idee 
Ik ben op het internet gaan zoeken naar inspiratie voor dit concept, ik heb op verschillende websites gekeken zoals pinterest en Awwwards, hier heb ik een mood board gemaakt om mijn idee verder uit te werken. De website van monopo vond ik heel gaaf, ik wilde mijzelf uitdagen om deze page load na de maken met ThreeJS. 



#### ThreeJS & Threlthe 

Ik ben naar youtube gegaan om tutorials op te zoeken om dit te leren. Ik heb meerdere tutorials gevolgd maar ik ben er al snel achter gekomen dat dit een project is voor een andere periode. Hetgeen wat ik tegen kwam was ontzettend complex, er was een tutorial waar ik over de eerste twee minuten twee uur heb gedaan zonder succes helaas.

Dit heeft mij laten inzien dat ik de opdracht beter met HTML, CSS en Javascript kon maken in Sveltekit dus dit ben ik gaan doen.

### Schetsen

Omdat ik een redelijk specifieke uitdaging voor mijzelf had gezet was het ontwerp al redelijk rond. Ik wilde door middel van happy accidents en creative coding mijn eindresultaat sterk laten beïnvloeden. Ik heb een basis schets gemaakt met een simpele breakdown om te kijken of wat ik in mijn hoofd had klopte. 

<img width="630" alt="image" src="https://github.com/milanrolie/back-to-static-creative-coding/assets/112857190/303be45d-cccb-44d9-8e15-b56ba5493c83">

<img width="782" alt="image" src="https://github.com/milanrolie/back-to-static-creative-coding/assets/112857190/f7cb1231-6132-4e9f-9e1f-5bd597411139">



### Code

Mijn animatie bestaat uit twee componenten, het eerste component is de “delayed” animatie en het tweede component de “page load”. In component één begin ik met een grote gradient achtergrond, hier is vervolgens een afbeelding overheen gezet die met een opacity en blur onderdelen van de achtergrond laat zien. Verder is er nog een SVG met ook een lage opacity, blur en CSS animatie. Hierboven is een titel geplaatst waar het concept te lezen is. 


In component twee blijft dezelfde gradient achtergrond en komt er een nieuwe afbeelding naar voren. Ook is er nieuwe tekst en komt de “sphere” in beeld. Deze sphere heeft ook een gradient background met daarover een afbeelding.

### De animatie
Ik de animatie gebeurd ontzettend veel. Het begint allemaal met de grote achtergrond die met een rotate, scale, blur, grayscale en position ingeladen wordt. Vervolgens komt de blob het scherm binnen met een CSS animatie, blur, scale en rotate. Ik heb geprobeerd alles te timen zodat het soepel in elkaar over loopt. Nadat de blob in beeld is komt de tekst binnen vliegen. Dit is gedaan door verschillende spans te gebruiken om de woorden individueel aan te roepen. Met een clipping mask worden de woorden uit het scherm gezet waardoor ze met een simpele animatie op de y as tevoorschijn komen. 

In component twee zijn eigenlijk de rollen van de animaties omgedraaid. Alles wat ik hierboven heb beschreven komt terug met net andere timings en eases. 

```js
 gsap.from(".gsap-img", {
      delay: 0,
      stagger: 0.1,
      duration: 3,
      scale: 2,
      //   opacity: .5,
      rotate: -40,
      ease: "power4.out",
    });

    gsap.from(".gsap-img", {
      duration: 6,
      css: {
        filter: "grayscale(100%)",
        filter: "blur(100px)",
        "-webkit-filter": "grayscale(100%)",
      },
      ease: "power4.out",
    });

    gsap.from(".gsap-img2", {
      duration: 6,
      css: {
        filter: "grayscale(100%)",
        filter: "blur(100px)",
        "-webkit-filter": "grayscale(100%)",
      },
      ease: "power4.out",
    });

    gsap.from(".blob", {
      duration: 4,
      scale: 0,
      ease: "Power4.easeInOut",
    });

    let tl = gsap.timeline();

    tl.from(".move", {
      delay: 2.6,
      y: "100%",
      duration: 1.2,
      ease: "Expo.easeOut",
      stagger: 0.5,
    });

    tl.to(".move", {
      delay: 0.5,
      y: "-102%",
      duration: 0.5,
      ease: "Expo.easeOut",
      stagger: 0.05,
    });

    tl.from(".move2", {
      delay: 2.6,
      y: "102%",
      duration: 1.2,
      ease: "Expo.easeOut",
      stagger: 0.5,
    });

    gsap.to(".gsap-img", {
      delay: 6,
      stagger: 0.1,
      duration: 5,
      scale: 2,
      opacity: 0,
      rotate: -40,
      ease: "power4.out",
    });

    gsap.from(".gsap-img2", {
      delay: 6,
      stagger: 0.1,
      duration: 5,
      scale: 2,
      opacity: 1,
      rotate: -40,
      ease: "power4.out",
    });

    gsap.to(".blob", {
      delay: 5,
      duration: 1,
      scale: 0,
      ease: "Power4.easeInOut",
    });
  });
```
