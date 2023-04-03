In de bouwfase zal ik de belangrijke delen van mijn code highlighten en uitleggen

# EJS
Ik gebruik in mijn code EJS syntax en hiermee kan ik de data uit de API inladen en de partials mee geven in mijn ejs bestand.
![image](https://user-images.githubusercontent.com/74552944/229631930-5dabbb95-7c92-4947-b05b-e9d9e3256c51.png)

## Partial(s)
Met de volgende code laad ik partials in / geef ik ze mee met het ejs bestand. In de partials kan je stukken code zetten waarvan je weet dat dit vaker terug zal komen. Wanneer deze code in een partial staat hoef je hem enkel alleen aan te roepen en mee te geven en zo hoef je maar 1 keer een stuk code te schrijven en kan je deze vaker mee geven met meerdere pagina's.

![image](https://user-images.githubusercontent.com/74552944/229632026-06c82e7f-c558-463a-a5a9-1113dcc01432.png)

![image](https://user-images.githubusercontent.com/74552944/229632430-cfb85670-9056-44be-9d8f-9ea65a9e3acf.png)

# CSS Custom Properties
In mijn css heb ik custom properties gemaakt voor code die ik vaker gebruik. Custom properties zijn net als partials. Je schrijft een stukje code en zet deze in een variabele en dan kan je die variabele vaak aanroepen waar nodig. Dat maakt onderhoud ook makkelijker zodat je dat maar op één plek hoeft aan te passen.

![image](https://user-images.githubusercontent.com/74552944/229632753-3f71e939-7719-44b9-bc25-f698cfbcf32a.png)

Hier zet ik mijn kleuren in custom properties.


# Server side code + API verbinding
Om een verbinding op te zetten tussen de server side en client side heb ik de volgende code geschreven:

![image](https://user-images.githubusercontent.com/74552944/229630752-122ee9f7-caf0-4613-9a87-222571e2f936.png)

**Uitleg van de code in grote lijnen**
Ik zet de url van de API in een variabele `const url = ('https://whois.fdnd.nl/api/v1/member/trisjan-mustamu')` en gebruik vervolgens deze variabele in de await fetch om de data te fetchen van de api en zet de fetch ook in een variabele 
`const data = await fetch(url).then(response => response.json())`. 
Vervolgens maak ik een route aan. Deze route is "/". Als deze route wordt opgeroepen dan moet de index gerendert worden en bij het renderen moet de data van de api meegegeven worden.

![image](https://user-images.githubusercontent.com/74552944/229634765-f4fc6e91-19c1-44df-9181-792e80590c09.png)