Om het gemakkelijk voor de gebruiker te maken om informatie te vinden van hun medicijn, zodat ze niet elke keer hun medicijn hoeven te scannen. De kans is namelijk groot dat ze vaak dezelfde medicijn gebruiken.

We hebben er gekozen om de meeste recente gescande data te bewaren. Alleen de manier waarop was nog onduidelijk. Wat we wel wisten was dat we gebruikers niet willen verplichten om in te loggen, dus verviel de optie voor de database weg. Dan blijven local storage en cookies over. Om achter te halen wat voor ons de beste optie was heb ik onderzocht wat het verschil precies is en voor wat voor doeleinden ze worden gebruikt. Om een keuze te kunnen maken.

* later tijdstip kunnen bekijken
* server side

## Wat is het verschil tussen local storage en cookies
Volgens het artikel van [Anum Siddiqui](https://medium.com/datadriveninvestor/cookies-vs-local-storage-2f3732c7d977#:~:text=Cookies%20and%20local%20storage%20serve,you%20more%20to%20work%20with.) zit het verschil voornamelijk in de manier waarop je het wilt gebruiken. Ze hebben namelijk andere doeleinden, local storage wordt client side gelezen en cookies daarentegen worden voornamelijk server side gelezen.

## Wat is het verschil tussen local storage en cookies _en sessions_
Op [Paulund](https://paulund.co.uk/local-storage-vs-session-storage-vs-cookie-storage) is een mooi overzicht te zien wat de verschillen zijn tussen de local storage en cookies en sessions. Ook uit dit artikel is het al gauw duidelijk dat er twee groepen zijn, client side of server side. Sessions behoren tot de client side groep.

### Cache en local storage
Caching en local storage lijken hetzelfde, maar toch zit er een [verschil](https://stackoverflow.com/questions/43519890/what-is-the-difference-between-local-storage-and-cache-in-the-browser#:~:text=What%20is%20the%20difference%20between%20local%20storage%20and%20cache%20in%20the%20browser%3F,-web%20google%2Dchrome&text=I%20know%20that%20cache%20is,stores%20in%20key%20value%20format.) in. Cache wordt gebruikt om bestanden te bewaren/onthouden en local storage word gebruikt om data te bewaren. Ook is het zo dat je als developer bijna tot geen controle hebt over de cache en met local storage heb je dat wel. Je kunt namelijk de local storage legen met behulp van javascript.

extra bronnen:
* [Verschil tussen cache en cookies - techblogout](https://medium.com/techblogout/whats-the-difference-between-cache-and-cookies-53e7f4f094bb)
* [cache en local storage - quora](https://www.quora.com/Should-I-use-localStorage-to-cache-assets)

## 🎬 Conclusie
In eerste instantie was de keuze tussen local storage en cookies, maar tijdens het onderzoeken kwam dus sessions erbij. Local storage viel al gauw af, we renderen op dit moment de pagina's server side. Dit geld ook voor sessions, maar ook omdat als de gebruiker de browser afsluit de data niet meer bestaat. We willen dat de data beschikbaar blijft ook al sluiten ze de browser af, zodat als ze later de applicatie bezoeken toch nog de geschiedenis kunnen in zien.

