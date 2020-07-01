# Code

In eerste instantie was de keuze tussen local storage en cookies, maar tijdens het onderzoeken kwam dus sessions erbij. Local storage viel al gauw af, we renderen op dit moment de pagina's server side.

Uiteindelijk is er gekozen voor sessions, omdat het vrij gevoelige data is waar we mee werken wouden we dat niet ergens opslaan. De sessions worden dus niet op de server opgeslagen, maar in de browser van de gebruiker en verwijderd op het moment dat ze hun browser afsluiten. Wat ervoor zorgt dat wij niks hoeven bij te houden van de gebruiker.

Daarnaast hebben we ook gekeken naar foto’s hier werd al gauw duidelijk dat memory storage de beste keuze was voor wat wij willen bereiken. Alleen liepen we tegen het probleem aan dat node-tesseract-ocr geen base64 string kon lezen. Tesseract.js kon dat wel en met wat extra tijd zouden we hier meer in kunnen verdiepen.

## Code
### upload
Hieronder is een voorbeeld van een stukje code waar ik mee bezig was. Uiteindelijk is dit niet doorgevoerd i.v.m tijd.

```jsx
const storage = multer.memoryStorage()
const upload = multer({ storage: storage }).single('medicineImage')

function scan(req,res) {
	const image = "data:image/jpeg;base64," + req.file.buffer.toString('base64');
	const result = await imageToText(image)        
  const medicines = await api.getMedicine(result)
	
	if(medicines) {
		// add new medicine id to history
	  if (req.session.medicineScans) {
			req.session.medicineScans.push(medicines[0].id);
	  } else {
			req.session.medicineScans = [];
		}

		res.render('pages/upload', { medicines, image: req.files[0].buffer});
	} else {
		res.render('pages/upload');
	}
}
// https://stackoverflow.com/questions/60450170/converting-objects-of-buffer-to-an-image
```

```html
<img src="<%= image %>" alt="" class="show-image">
```

<details><summary>🔐 Privacy onderzoek </summary>

Naar aanleiding van de discussie over privacy aan het eind van het vorige blok met real time web. Was dit project het perfecte project waar ik dit kan toepassen. Alhoewel ik zelf niet zo heel veel heb met privacy, wil ik mij hier wel meer in verdiepen, zeker als het gaat om gevoelige data waar wij mee te maken krijgen.

Dit leidde tot een onderzoek naar op wat voor manieren ik afbeeldingen tijdelijk bij kon houden, zonder echt iets op te slaan. Daar komt ook nog bij dat we gebruik maken van een package genaamd node-tesseract-ocr voor OCR.

Om het gemakkelijk voor de gebruiker te maken om informatie te vinden van hun medicijn, zodat ze niet elke keer hun medicijn hoeven te scannen. De kans is namelijk groot dat ze vaak dezelfde medicijn gebruiken.

## 🕵️‍♀️ Onderzoek

We hebben er gekozen om de meeste recente gescande data te bewaren. Alleen de manier waarop was nog onduidelijk. Wat we wel wisten was dat we gebruikers niet willen verplichten om in te loggen, dus verviel de optie voor een database weg. Dan blijven local storage en cookies over. Om achter te halen wat voor ons de beste optie was heb ik onderzocht wat het verschil precies is en voor wat voor doeleinden ze worden gebruikt. Om een keuze te kunnen maken.

- later tijdstip kunnen bekijken
- server side

## Wat is het verschil tussen local storage en cookies

Volgens het artikel van [Anum Siddiqui](https://medium.com/datadriveninvestor/cookies-vs-local-storage-2f3732c7d977#:~:text=Cookies) zit het verschil voornamelijk in de manier waarop je het wilt gebruiken. Ze hebben namelijk andere doeleinden, local storage wordt client side gelezen en cookies daarentegen worden voornamelijk server side gelezen.

## Wat is het verschil tussen local storage en cookies *en sessions*

Op [Paulund](https://paulund.co.uk/local-storage-vs-session-storage-vs-cookie-storage) is een mooi overzicht te zien wat de verschillen zijn tussen de local storage en cookies en sessions. Ook uit dit artikel is het al gauw duidelijk dat er twee groepen zijn, client side of server side. Sessions behoren tot de client side groep.

### Cache en local storage

Caching en local storage lijken hetzelfde, maar toch zit er een [verschil](https://stackoverflow.com/questions/43519890/what-is-the-difference-between-local-storage-and-cache-in-the-browser#:~:text=What) in. Cache wordt gebruikt om bestanden te bewaren/onthouden en local storage word gebruikt om data te bewaren. Ook is het zo dat je als developer bijna tot geen controle hebt over de cache en met local storage heb je dat wel. Je kunt namelijk de local storage legen met behulp van javascript.

extra bronnen:

- [Verschil tussen cache en cookies - techblogout](https://medium.com/techblogout/whats-the-difference-between-cache-and-cookies-53e7f4f094bb)
- [cache en local storage - quora](https://www.quora.com/Should-I-use-localStorage-to-cache-assets)

</details>


## Zoekfunctie
In de eerste week had ik mij gefocust op de zoekfunctie in combinatie met de functie om de juiste medicijn te vinden nadat de medicijn gescand is. De functies leken in eerste instantie vrijwel op elkaar.

<img src="https://user-images.githubusercontent.com/8554238/86166379-fb6a2900-bb14-11ea-9664-a429247cec77.png" width="50%" alt="medicine-search-v0">
<img src="https://user-images.githubusercontent.com/8554238/86166376-fa38fc00-bb14-11ea-9703-c3de5fa2c6b7.png" width="50%" alt="medicine-search-v0-object">

Als eerst ben ik gaan kijken naar op welke manier ik de gescande data het best kon vergelijken met de medicijn API. Heel gauw kwam al de conclusie dat hetgeen wat we nodig hadden te complex was om zelf te schrijven en kwam ik string similarity tegen. Wat een vrij simpele package was die de beste match kon vinden. Door strings te vergelijken met elkaar.

```jsx
const stringSimilarity = require('string-similarity');

// search function
async function getMedicine(name) {
    const medicines = await fetch()
    const mediceneNames = medicines.map(medicine => medicine.name)
    const medicine = stringSimilarity.findBestMatch(name, mediceneNames)
    return medicine.bestMatch
}
```

Uiteindelijk was string similarity wat meer geschikt in combinatie met de scanner, omdat er meer kans is dat de data die gescand is bepaalde karakters verkeerd leest of gewoonweg niet. Vervolgens ben ik gaan kijken naar een fuzzy search voor de zoekfunctie. Dit zorgt ervoor dat je meerdere relevante resultaten terugkrijgt en niet exact de juiste tekst hoeft in te typen.

```jsx
const FuzzySearch = require('fuzzy-search');
const allMedicines = fetch();

// find correct medicine by name
async function searchMedicine(value) {
    const medicines = await allMedicines
    const fuzzy = new FuzzySearch(medicines, ['name', 'registrationNumber'], { sort: true });
    const result = fuzzy.search(value);    
    return result
}
```

## De API een keer ophalen

In de laatste week heb ik gekeken naar het ophalen van de API per dag. Op dit moment halen we de data een keer op als we de server op starten, maar het zou zo kunnen zijn dat de API wordt geüpdatet. Dat zou betekenen dat de data op de server niet meer up-to-date is, wat niet ideaal is voor een applicatie waar het gaat om medicijnen. Je wilt daar de meest recente data van hebben, het gaat hier namelijk om de gezondheid van de gebruikers.

```jsx
const nodeFetch = require('node-fetch');
const allMedicines = fetch(); //get medicine data once

async function fetch() {
    const url = 'https://hva-cmd-meesterproef-ai.now.sh/medicines'
    const response = await nodeFetch(url)
    const json = await response.json()
    return json
}
```

Tijdens mijn onderzoek kwam ik [node-schedule](https://www.npmjs.com/package/node-schedule)  tegen. Hiermee kun je dus eens in de zoveel keer een functie uit laten voeren, wat ideaal was voor onze applicatie. Een vervolgstap hierop zou iets zijn waar de groep van Damian en Leroy het over hadden, ik noem het voer nu het bucket systeem.

## Medicijn detailpagina

Voor de zoekpagina hebben ben ik gaan kijken voor een detailpagina. Hier maak ik gebruik van de fetchOne functie en geef ik de ID van het medicijn mee als parameter. Om vervolgens de juiste medicijn informatie op te halen.

```jsx
// find one medicine by id
async function getMedicine(id) {
    const medicine = await fetchOne(id);
    return medicine
}
```

Vervolgens doe ik een request naar de API voor 1 medicijn.

```jsx
async function fetchOne(id) {
    const url = `https://hva-cmd-meesterproef-ai.now.sh/medicines/${id}`
    const response = await nodeFetch(url)
    const json = await response.json()
    return json
}
```

## Medicijn geschiedenis

### modules/api.js

Aan de hand van de array met de ids filter ik door de medicijnen data van de API. Waar alleen de medicijnen worden teruggegeven met de juiste id.

```jsx
// find multiple medicines by id
async function getAllMedicines(ids) {
    const medicines = await allMedicines
    const medicinesArray = medicines.filter(medicine => ids.includes(medicine.id))
    return medicinesArray;
}
```

### server.js

```jsx
const session = require('express-session')

app
	.use(session({
		secret: process.env.KEY,
		resave: false,
		saveUninitialized: true,
	}))
```

### routes/home.js

Als de gebruiker op de homepagina is check ik eerst of de medicineScans sessions al bestaat en als dit het geval is wordt de laatst gescande medicijn opgeslagen. En anders word de medicineScans sessions aangemaakt.

```jsx
module.exports = async (req, res) => {
		// if session exist show scanned history
    if(req.session.medicineScans) {
        const medicineIds = req.session.medicineScans;
        const history = await getHistory(medicineIds)
        res.render('index', { history })
    } else {
        req.session.medicineScans = [];
        res.render('index')
    }
}
```

Hieronder is een simpele functie waarmee ik met behulp van een array met de gescande ids, de juiste medicijnen teruggeef.

```jsx
async function getHistory(medicineScans){
    const medicineHistory = await api.getAllMedicines(medicineScans)
    return medicineHistory;
}
```

## Medicijn popup

We hebben ons de eerste paar weken gefocust om de functionaliteiten op de server goed werkend te krijgen. Het idee was om de belangrijkste functionaliteiten ook zouden werken zonder Javascript en daarna te kijken wat we konden enhancen/verbeteren met Javascript.

Op het moment dat er geen Javascript beschikbaar is, zal de gebruiker naar `/medicine/16200` worden doorgelinkt.

### Serverside only

### partials/medicine.ejs

Hieronder is een voorbeeld van een medicijn die gerenderd is.

```jsx
<article>
	<span>RVG 23529</span>
	<h2>
		<a href="/medicine/16200">Seretide Diskus 50 microgram/100 microgram/dosis - inhalatiepoeder, voorverdeeld</a>
	</h2>
</article>
```

### modules/api.js

```jsx
// find one medicine by id
async function getMedicine(id) {
    const medicine = await fetchOne(id);
    return medicine
}
```

Als gebruikers Javascript aan hebben staan en/of een goede verbinding hebben met het internet, wordt het opgevangen door een Javascript functie, dit gebeurt client side. 

### Client side

Als eerst schoon ik als het ware de URL op naar de juiste URL die ik vervolgens nodig heb om de medicijn informatie op te vragen. Vervolgens maak ik fetch request naar de server met de url, die bestaat uit de id van het medicijn. En vervolgens krijg ik een tekst als response terug, waar de HTML in zit.

```jsx
const url = event.target.href.split('medicine/').join('');
const response = await fetch(url);
const medicine = await response.text();
```

### Serverside

### server.js

```jsx
.get('/:id', medicine.partial)
```

### partials/medicine.ejs

En serverside render ik alleen een article met de medicijngegevens met EJS. 

```jsx
<article>
	<h2><span>Medicijn naam</span><%= medicine.name %></h2>
		<% if(medicine.activeIngredient) {%>
			<h3><span>Actieve ingredienten</span><%= medicine.activeIngredient %></h3>
		<% } else{ %>
			<p>Geen actieve stoffen gevonden</p>
		<% } %>
		<p><span>Registratie nummer</span><%= medicine.registrationNumber %></p>
</article>
```

Vervolgens insert ik de medicijn informatie in de HTML.

```jsx
searchList.insertAdjacentHTML('afterend', medicine);
```

Hieronder is de volledige code te zien.

### Client side

```jsx
// medicine detail popup, generated server sided
async function popup(event) {
    const popup = document.querySelector('.popup');
    event.preventDefault();
    
    if (popup) {
        popup.remove();
    }

    const url = event.target.href.split('medicine/').join('');
    const response = await fetch(url);
    const medicine = await response.text();

    searchList.insertAdjacentHTML('afterend', medicine);
}

links.forEach(link => {
	link.addEventListener('click', popup)
});
```

### Serverside

```jsx
.get('/:id', medicine.partial)
```

```jsx
<article>
	<h2><span>Medicijn naam</span><%= medicine.name %></h2>
		<% if(medicine.activeIngredient) {%>
			<h3><span>Actieve ingredienten</span><%= medicine.activeIngredient %></h3>
		<% } else{ %>
			<p>Geen actieve stoffen gevonden</p>
		<% } %>
	<p><span>Registratie nummer</span><%= medicine.registrationNumber %></p>
</article>
```

<hr>

Volgende [♻️ Prototype iteraties](https://github.com/nlvo/meesterproef-1920/wiki/Prototype)<br>