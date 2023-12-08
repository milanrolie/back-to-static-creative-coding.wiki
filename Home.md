## Delayed blurs and gradients page load

### Het idee 
Ik ben op het internet gaan zoeken naar inspiratie voor dit concept, ik heb op verschillende websites gekeken zoals pinterest en Awwwards, hier heb ik een mood board gemaakt om mijn idee verder uit te werken. De website van monopo vond ik heel gaaf, ik wilde mijzelf uitdagen om deze page load na de maken met ThreeJS. 

#### ThreeJS & Threlthe 

Ik ben naar youtube gegaan om tutorials op te zoeken om dit te leren. Ik heb meerdere tutorials gevolgd maar ik ben er al snel achter gekomen dat dit een project is voor een andere periode. Hetgeen wat ik tegen kwam was ontzettend complex, er was een tutorial waar ik over de eerste twee minuten twee uur heb gedaan zonder succes helaas.

Dit heeft mij laten inzien dat ik de opdracht beter met HTML, CSS en Javascript kon maken in Sveltekit dus dit ben ik gaan doen.

### Schetsen

Omdat ik een redelijk specifieke uitdaging voor mijzelf had gezet was het ontwerp al redelijk rond. Ik wilde door middel van happy accidents en creative coding mijn eindresultaat sterk laten beïnvloeden. Ik heb een basis schets gemaakt met een simpele breakdown om te kijken of wat ik in mijn hoofd had klopte. 

### Code

Mijn animatie bestaat uit twee componenten, het eerste component is de “delayed” animatie en het tweede component de “page load”. In component één begin ik met een grote gradient achtergrond, hier is vervolgens een afbeelding overheen gezet die met een opacity en blur onderdelen van de achtergrond laat zien. Verder is er nog een SVG met ook een lage opacity, blur en CSS animatie. Hierboven is een titel geplaatst waar het concept te lezen is. 

In component twee blijft dezelfde gradient achtergrond en komt er een nieuwe afbeelding naar voren. Ook is er nieuwe tekst en komt de “sphere” in beeld. Deze sphere heeft ook een gradient background met daarover een afbeelding.

### De animatie
Ik de animatie gebeurd ontzettend veel. Het begint allemaal met de grote achtergrond die met een rotate, scale, blur, grayscale en position ingeladen wordt. Vervolgens komt de blob het scherm binnen met een CSS animatie, blur, scale en rotate. Ik heb geprobeerd alles te timen zodat het soepel in elkaar over loopt. Nadat de blob in beeld is komt de tekst binnen vliegen. Dit is gedaan door verschillende spans te gebruiken om de woorden individueel aan te roepen. Met een clipping mask worden de woorden uit het scherm gezet waardoor ze met een simpele animatie op de y as tevoorschijn komen. 

In component twee zijn eigenlijk de rollen van de animaties omgedraaid. Alles wat ik hierboven heb beschreven komt terug met net andere timings en eases. 
