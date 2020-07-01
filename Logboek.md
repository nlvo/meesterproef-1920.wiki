## 🚧 Sprint planning per week
week 1
- debriefing
- zoekfunctie
- api fetch
- mockup scan functionaliteit

week 2
- opzet design system en onderzoek kleuren
- detailpagina met medicijn ophalen serverside

week 3
- user interface en user experience
- opslaan van recent gescande medicijnen
- privacy onderzoek

week 4
- upload page
    - functionaliteit in stappen
    - user interface en user experience
- camera gebruiken onderzocht
- tijdelijk opslaan van foto's i.v.m. privacy

week 5
- update zoekfunctionaliteit
- ophalen van informatie over de medicijn clientside
- API eenmalig ophalen (nagedacht over een keer per dag met een cronjob npm ophalen)
- geholpen met error handling

# Logs
Hieronder heb ik wat meer details per dag, over mijn werkzaamheden.

## Sprint 0 `week 21`
### 18 may 2020
Meeting the client
Bespreken hoe de samenwerking gaat werken
En branches creëeren/uitleggen

### 19 may 2020
Debriefing maken

### 20 may 2020
API data binnenhalen en werken aan de zoekfunctie
Zorgen dat het werkt met de scanfunctie

### 21-22 may 2020
Hemelvaarts

## sprint 1 `week 22`
### 25 may 2020
📹 Eerste demo

### 26 may 2020
Geholpen met Tesseract OCR vervangen met node-tesseract-ocr en deployen met Heroku.
Zoekfunctie werkend en laten testen.
Design system opzetten en onderzoek doen naar kleuren

### 27 may 2020
Feedback gesprek met Laurens
Vraag gesteld over mappenstructuur en samenwerken in github.
Gewerkt aan de detailpagina functionaliteit om de juiste medicijn op te halen serverside
Ook gewerkt aan de zoekfunctie, gekeken naar fuse.js.

### 28 may 2020
Feedback gesprek met Koop en gevraagd om feedback over de userflow van de applicatie. Er waren wat onduidelijkheden voor iemand die dit project voor het eerst zag. De upload functionaliteit zou beter zijn als het in meerdere stappen zou worden opgedeeld.
Zoekfunctie aangepast en maakt nu gebruik van een andere package genaamd FuzzySearch, iets simpeler en beter voor onze case.

### 29 may 2020
📹 Demo 2
Positieve feedback van de opdrachtgever
Focussen op UX van de applicatie en het verbeteren van de huidige functionaliteiten.

### 2 june 2020
Geüploade medicijn geschiedenis bijhouden aan de hand van cookies en ook werkend.

### 3 june 2020
Feedback gesprek met Laurens. Gevraagd over het gebruik van cookies en of het een goed idee is.
Vanuit de feedback kwamen een paar dingen tevoorschijn, namelijk medicijngegevens zijn gevoelige data en je kunt niet zomaar cookies bijhouden daarvoor moet je toestemming vragen.

### 4 june 2020
Feedback gesprek met Koop. Tijdens de feedback had ik gevraagd voor wat tips over, hoe kun je ervoor zorgen dat een detailpagina met vrij weinig informatie, niet zo leeg voelt op een desktop.

### 5 june 2020
📹 Demo 3

### 8 june 2020
Code opschonen/functie beter benoemen
Tijdelijk afbeelding opslaan uitproberen

### 9 june 2020
Stapsgewijs uploaden en scannen

### 10 june 2020
Feedback gesprek met Laurens. Gevraagd of het handig is om de API data elke keer op te halen als je een medicijn scanned. En het was beter om een keer de data op te halen en opslaan op de server memory en per dag te checken of de data nog up-to-date is. Ook was het zo dat de server met meerdere gebruikers misschien slomer kon worden.

### 11 june 2020
Feedback gesprek met Koop. Zoals gewoonlijk feedback op de UX. Dit keer op de designs gemaakt in figma. Veel UX tips gekregen, maar ook wat ik wel al goed deed en wat er verbeterd kan worden.
Optie om je camera te gebruiken mogelijkheid bekijken en testen.
Stapsgewijs uploaden werkend.

### 12 june 2020
📹 Demo 4
Aan de zoekfunctie gewerkt, hier en daar wat fixes en gekeken naar de SCSS structuur en wat aangepast hierin.

### 15 june 2020
Popup met medicijngegevens clientside met javascript ophalen werkend gekregen.

### 16 june 2020
Aanpassen/werken aan de design rationale

### 17 june 2020
Aanpassen/werken aan de design rationale

### 18 june 2020
🚀 Final Project Demo

### 19 june 2020
🎤 Presentatie

<hr>

Volgende [🤔 Reflectie](https://github.com/nlvo/meesterproef-1920/wiki/Reflectie)<br>