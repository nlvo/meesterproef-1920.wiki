![logo](https://user-images.githubusercontent.com/8554238/86161143-19339000-bb0d-11ea-96b0-9e4fec3fb942.png)

We hebben voor dit project gekozen voor de kleur teal (blauw/groen) als hoofdkleur en als accent hebben we gekozen voor een wat zachte roze/rode kleur. Blauw staat dus voor het vertrouwen en de groene tint staat voor gezondheid/welzijn en roze/rode voor het zorgzame gedeelte van de applicatie. Nadat we de kleuren voor de applicatie had gekozen zijn we begonnen met een simpele opzet van een styleguide in Figma. Dit is dan ook het begin van de design system, zodat het ontwerp consistent blijft en het makkelijker is om samen te werken.

<details><summary> Kleur onderzoek </summary>

## 🔎 Vooronderzoek

Zelf ben ik geen actieve medicijngebruiker en hierdoor had ik niet zo'n goed beeld bij waarvoor "actieve ingrediënten" in een medicijn voor dienden. Er werd mij verteld dat het aangaf uit welk stof het medicijn voornamelijk bestaat, maar wat kun je precies met deze informatie. Dus ben ik dit gaan onderzoeken.

**Wat zijn actieve ingrediënten?**

Actieve ingrediënt is niks anders dan het werkzame stof, wat zorgt voor de werking van de medicijn. Wat het zo belangrijk maakt ligt hem in het feit dat er veel merken op de markt zijn, die een eigen naam hebben gekregen. Dit zorgt ervoor dat het lijkt alsof je 2 verschillende medicijnen hebt, maar in werkelijkheid heb je gewoon twee verschillende merken van bijvoorbeeld paracetamol. En dit kan gevaarlijk zijn als je niet aan de dosis houd.

[https://www.tga.gov.au/book/prominence-active-ingredients-medicine-labels#whatis](https://www.tga.gov.au/book/prominence-active-ingredients-medicine-labels#whatis)

Om een beter beeld te krijgen bij wat we voor applicatie we gaan maken ben ik begonnen met een simpele mindmap. Wat voor kleuren of gevoel wil ik de gebruiker geven op het moment dat ze Meddy gebruiken. Vanuit dit ben ik dan ook mijn kleuren onderzoek gestart.
![mindmap-meddy](https://user-images.githubusercontent.com/8554238/86162167-ac20fa00-bb0e-11ea-84b0-99e8548faa8d.png)

## 🔎 Kleuren onderzoek
Meddy is een applicatie waarbij gebruikers hun medicijndoosje kunnen scannen en op basis daarvan extra informatie verkrijgen. Hierbij is vooral mijn uitdaging om ervoor te zorgen dat de applicatie niet alleen gemakkelijk te gebruiken is, maar ook betrouwbaar is en dit ook uitstraalt.

_Het idee is namelijk dat Meddy een soort hulpmiddel wordt waar gebruikers naar reiken als ze wat informatie willen over een medicijn. En een vriendelijke hulpmiddel zijn die het gevoel geven dat ze er altijd voor je zijn, en aan wie je ook graag wat wilt vragen._

* vriendelijke
* zorgzame (caring)
* betrouwbare

**Betrouwbaar/zorgzaam**
De applicatie geeft informatie over medicijnen en dit alleen al gaat over de gezondheid van de gebruikers. En je wilt ze dus ook het gevoel geven dat ze op het juiste adres zijn.

**Vriendelijk**
Naast dat het betrouwbaar is, wil ik de gebruiker het gevoel geven dat het een vriendelijke applicatie is. Die als je hulp nodig heeft, je even helpt en wat uitleg geeft over je medicijn. Net alsof je bij de apotheek geholpen wordt door een van de vriendelijke medewerkers.

Om het gevoel over te brengen heb ik een klein onderzoek gedaan naar wat bepaalde kleuren betekenen en hoe ze vaak gebruikt worden. Om een idee te krijgen welke kleuren goed passen bij ons concept.

![Kleuren psychologie](https://visme.co/blog/wp-content/uploads/2015/07/Color-Psychology-1024x897.jpg.jpg)
[https://visme.co/blog/color-psychology-in-marketing-and-brand-identity-part-2/](https://visme.co/blog/color-psychology-in-marketing-and-brand-identity-part-2/)

![Kleuren voor brand](https://wp-en.oberlo.com/wp-content/uploads/2019/05/Brand-color-psychology.png)
[https://www.oberlo.com/blog/color-psychology-color-meanings](https://www.oberlo.com/blog/color-psychology-color-meanings)
[https://venngage.com/blog/brand-colors/](https://venngage.com/blog/brand-colors/)

Uit de artikelen die ik gelezen heb komt blauw het meest naar voren als betrouwbaar. En groen komt vaak terug als het gaat om gezondheid. Dit heb ik dan gebruik als leidraad voor het kiezen van het kleurenpalet.

## 🎨 Kleurenpalet
Uiteindelijk heb ik gekozen voor de kleur teal (blauw/groen) als hoofdkleur en als accent heb ik gekozen voor een wat zachte roodroze kleur. Blauw staat dus voor het vertrouwen en de groene tint staat voor gezondheid/welzijn en roodroze voor het zorgzame gedeelte van de applicatie.

Nadat ik de kleuren voor de applicatie had gekozen ben ik begonnen met een simpele opzet van een styleguide in Figma. Dit is dan ook het begin van de design system, zodat het ontwerp consistent blijft en het makkelijker is om samen te werken.

[figma styleguide](https://www.figma.com/file/svq0SKHUu0AqX2cO7k2xmT/medi?node-id=1%3A817)

</details>

## Ontwerpen
### Live scanning
Een van onze eerste ideeën was om een live scanner te maken. Waar het gemakkelijker voor de gebruiker is om te zien of hetgeen dat ze voor de camera houden ook gelezen kan worden. Er is dus vrijwel meteen feedback voor gebruikers. Hier hebben wij ook een paar schermen voor ontworpen, dit is een eerste versie.

![live-scan](https://user-images.githubusercontent.com/8554238/86161094-09b44700-bb0d-11ea-862d-e850ce7de828.png)

<details><summary> BTS schetsen </summary>

### ✏️ Schetsen
Voordat we begonnen waren met het uitwerken van de schermen, hebben we eerst wat ideeën geschetst om een idee te krijgen wat we gingen maken.

![sketch-meddy](https://user-images.githubusercontent.com/8554238/86162648-72042800-bb0f-11ea-9520-70ede3677e39.png)

Dit hebben we ook omgezet naar een simpele mockup, om de opdrachtgever een idee te geven hoe het eruit komt te zien. We hebben gekozen om nog geen kleuren toe te voegen, omdat we in eerste instantie de focus op functionaliteit hadden gelegd en pas rond de tweede/derde week meer gingen focussen op de design.

<img width="25%" alt="mockup" src="https://user-images.githubusercontent.com/8554238/86276436-261bb680-bbd5-11ea-97eb-1f626c49c97b.png">

<hr>

</details>

Tijdens het ontwerpen kwamen we al gauw achter dat deze versie vrijwel afhankelijk zal zijn van Javascript. En hebben we ook gekeken naar het uploaden van een afbeelding en dit op de server af te vangen.

Hiervoor hebben we een aantal schermen ontworpen. Het idee is dat de gebruiker een foto kan uitkiezen die vervolgens meteen wordt gescand. Dit werd al gauw onduidelijk en het geeft het de gebruiker minder controle over wat er gebeurt.

Aan de hand van de feedbackgesprekken hebben we er ook gekozen om het in 2 stappen op te breken. Waardoor de gebruiker eerst een foto kiest en vervolgens de optie krijgt om de foto te scannen.

### Upload
![https://camo.githubusercontent.com/3e3e596a7ab726c3d3f050008e8037cb021cc1fa/68747470733a2f2f696d6775722e636f6d2f643062623551752e706e67](https://camo.githubusercontent.com/3e3e596a7ab726c3d3f050008e8037cb021cc1fa/68747470733a2f2f696d6775722e636f6d2f643062623551752e706e67)

<details><summary>💭 Uitleg per scherm</summary>

### Scherm 1 - Home
De primaire actie bevindt zich op het bovenste gedeelte van de applicatie. Daarom hebben we gekozen om twee derde van het scherm hiervoor te gebruiken. En een derde is voor het bijhouden van recent gescande medicijnen, zodat de gebruiker dit later weer opnieuw kan bekijken. Voor de hoofdfunctionaliteit hebben we gekozen voor een contrasterende kleur, zodat het wat meer opvalt en de gebruikers aandacht trekt. Ook hebben we zoveel mogelijk rekening gehouden met de hoeveelheid kleurcontrast.

### Scherm 2 - Kies een foto
De upload stappen zijn vrij simpel gehouden, zodat de gebruiker kan focussen op een hoofdactie per pagina. Het minimale wat ze nodig hebben laten we zien. Als eerst kunnen ze ervoor kiezen om een foto te maken of om er een uit te kiezen.

### Scherm 3 - Foto gekozen
Nadat een foto uitgekozen is laten we pas de scan button zien.

### Scherm 4 - Foto scannen met resultaat
Op het moment dat er informatie gevonden is komt er een soort popup naar boven met een transitie. Om de gebruikers aandacht te trekken maar ook om te laten zien dat er nieuwe informatie beschikbaar is. Ook hebben we ervoor gekozen omdat er net te weinig informatie is voor een hele pagina. Naast de popup over de medicijn krijgt de gebruiker ook de tekst die gescand is uit de foto te zien. Die zit achter de popup voor als ze het willen bekijken.

### Scherm 5 - Foto scannen zonder resultaat
Als gebruikers een foto uploaden die of van slechte kwaliteit is of niet gelezen kan worden, willen we feedback geven. Om gebruikers te helpen met het achterhalen wat er fout is gegaan. In dat geval zijn er twee soorten scenario’s:

_Scenario 1: De foto is niet duidelijk en er kan geen tekst worden gevonden._

_Scenario 2: De foto is duidelijk, maar de medicijn kan niet gevonden worden._

Bij beide scenario's willen we de gebruiker zo snel mogelijk feedback geven. In de eerste scenario willen we gebruikers meteen laten weten er is geen tekst gevonden, zodat ze niet onnodig moeten wachten tot er een medicijn wordt gezocht.

</details>

<hr>

Volgende [👩‍💻 Code](https://github.com/nlvo/meesterproef-1920/wiki/Code)<br>