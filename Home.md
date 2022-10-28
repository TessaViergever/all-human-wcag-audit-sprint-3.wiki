# DEELTAAK Sprint 3 - All Human WCAG Audit

## _Deze opdracht is done als:_

 _✔ Je hebt een Lighthouse test gedaan op een bestaande website en de test is gedocumenteerd in de Wiki van deze deeltaak<br>_
 _✔ Je hebt een keyboard navigatie test gedaan op een bestaande website en gedocumenteerd in de wiki<br>_
 _✔ Je hebt een screenreader check test gedaan op een bestaande website en gedocumenteerd in de wiki<br>_
 _... Je hebt interactive elements test gedaan op een bestaande website en gedocumenteerd in de wiki<br>_
 _✔ Je hebt headings and landmarks test gedaan op een bestaande website en gedocumenteerd in de wiki<br>_


## 1. Skyscanner Lighthouse test
![26-10-22-skyscanner-lighthouse-test-2-](https://user-images.githubusercontent.com/112861180/197989307-d7a1fe25-f0fa-41f2-bab1-a75bab381603.png)


### Lighthouse rapport: problemen

#### ARIA 

ARIA (Accessible Rich Internet Applications) is bedoeld om interface elementen te kunnen voorzien van context en werking om toegankelijkheid te verbeteren. Met (nette) HTML kom je al een heel eind maar het kan zijn dat HTML elementen niet beschrijvend genoeg zijn, dan kun je ARIA gebruiken.
- ARIA roles ken je toe om duidelijk te maken om welk type interface element het gaat
- ARIA kenmerk geeft vervolgens aan in welke staat de ARIA role zich bevindt (Als de role verkeerd gekoppeld is, worden de kenmerken automatisch ongeldig.)
<br>
-> Je zou dit in de code kunnen oplossen door de juiste koppeling te maken tussen de ARIA roles en kenmerken.
<br>
<br>
<img width="600" alt="Uitslag Ligthouse accessibility test van homepage Skyscanner: problemen Aria (deel 1)" src="https://user-images.githubusercontent.com/112861180/197988944-2a9e8e0e-b2b8-4bbb-a7cc-4682e49494eb.png">

<img width="600" alt="Uitslag Ligthouse accessibility test van homepage Skyscanner: problemen Aria (deel 2)" src="https://user-images.githubusercontent.com/112861180/197988966-89c7e93a-0b62-410d-b53f-d3012d3b1608.png">



 #### Navigatie 


Bepaalde HTML elementen komen standaard al als "tabbaar" (link, buttons etc). Andere elementen niet, deze kun je met tabindex="0" focus geven zodat deze genavigeerd kan worden met de Tab toets op het toetsenbord. De default volgorde van Tabben is de volgorde van de DOM (HTML document). Bij gebryik van tabindex="0" op een element blijft de volgorde van de DOM zoals hij is. Een positieve waarde (bijv. tabindex="5") gebruik je om die default volgorde aan te passen. Hoe hoger het getal, hoe hoger dit element komt in de Tab volgorde. Een nadeel hiervan is dat het onvoorspelbaar en verwarrend kan zijn voor mensen die afhankelijk zijn van hun toetsenboard voor navigatie. Je kunt ook een negatieve waarde (bijv. tabindex="-1") gebruiken. Dit zorgt ervoor dat een element tabbaar is, maar niet automatisch toegevoegd wordt aan de tab volgorde. Dit kun je vervolgens met JavaScript activeren. In bepaalde situaties kan dit handig zijn.

-> oplossing in de code zou kunnen zijn: geen positieve tabindex gebruiken maar de volgorde in de DOM aanpassen.

<img width="600" alt="Uitslag Ligthouse accessibility test van homepage Skyscanner. Problemen navigatie" src="https://user-images.githubusercontent.com/112861180/197990785-ca362b41-95e4-462a-a402-711a5194454c.png">



### Lighthouse rapport: goede uitkomsten

<img width="600" alt="Uitslag Ligthouse accessibility test van homepage Skyscanner: geslaagde controles (deel 1)" src="https://user-images.githubusercontent.com/112861180/197991122-706cd5ce-2efa-4425-bee3-797c6d519bb0.png">

<img width="600" alt="Uitslag Ligthouse accessibility test van homepage Skyscanner: geslaagde controles (deel 2)" src="https://user-images.githubusercontent.com/112861180/197991709-0a04ff79-f233-4b34-9ed9-50db4ffdb0bd.png">


## 2. Handmatige tests

Aanpak
* Lees de handmatige checks die in het Lighthouse rapport worden genoemd✔
* Vergelijk de lijst met de checklist van de A11Y Project checklist. Je zult dan zien dat hier (ongeveer) dezelfde checks staan maar dan anders georganiseerd✔
* Begin met het testen van de website met je keyboard, zoals beschreven in het artikel "How To Do an Accessibility Review - Start with the keyboard"✔
* Test de website met een screenreader, zoals beschreven in het artikel "How To Do an Accessibility Review - Try it with a screen reader"✔
* Test de interactive elements en headings and landmarks van de website, zoals beschreven in het artikel "How To Do an Accessibility Review"
* Documenteer je bevindingen in de Wiki


### Keyboard test

Een aantal van de buttons worden overgeslagen bij tab test, die heb ik op het screenshot omcirkeld:
![27-10-22-skyscanner-tab-test](https://user-images.githubusercontent.com/112861180/198561229-c8bbc477-6a6b-4c6a-847d-770594195ebb.png)

Ook wordt de H1 overgeslagen. Ik vind het erg verwarrend.

### Screen reader test

Ik heb NVDA screen reader gebruikt voor deze test. Op de website van Skyscanner kom ik meerdere dingen tegen die niet goed werken of waarvan ik het niet duidelijk/goed vind werken. Hieronder twee voorbeelden.

De screenreader noemt hier telkens een lijst met 3 items (vliegtickets, hotels, autoverhuur) maar ik heb geen idee dat ik bijv. bij Londen zit te kijken, of in Berlijn.
![28-10-22-Skyscanner-screenreadertest-problemen-1](https://user-images.githubusercontent.com/112861180/198567248-573a6445-9794-4eb0-b182-a0711a97d674.png)
<br>
<br>
In onderstaand screenshot is het niet mogelijk om met de tab/pijltjes toetsen een datum te selecteren. De maand is wel aanpasbaar maar het selecteren van een specifieke datum (wat de bedoeling is van dit veld..) is mij niet gelukt. 

<img width="400" alt="Screenshot Skyscanner. Screen reader test probleem: datum selecteren niet mogelijk" src="https://user-images.githubusercontent.com/112861180/198570272-47ab03d3-b42c-47ee-9b8d-ea2cbc32b018.png">

### Test interactive elements, headings en landmarks

Ik heb de elementen geinspecteerd en gezocht of er gebruik is gemaakt van H1, H2 etc. Dit is wel het geval. Ik begreep alleen niet waarom de H1 van de pagina ergens onderaan leek te staan. Wellicht een strategisce SEO zet?
![28-10-22-Skyscanner-elements-test-h1](https://user-images.githubusercontent.com/112861180/198582271-d69fc0e4-5910-4096-9511-54804c3f21d8.png)
<br>
<br>
De interactieve elementen op de website van Skyscanner (buttons/linkjes die op hoover van state veranderen) zijn in hun "unhoovered state" niet altijd herkenbaar als klikbaar. Linkjes krijgen pas een underline als je eroverheen hooverd bijvoorbeeld. Buttons krijgen pas een andere kleur of schaduw als je eroverheen hooverd. Ook is het kleurcontrast daar vrij subtiel en kan ik me voorstellen dat dit voor sommige mensen lastig te onderscheiden kan zijn. Ik kon de color contrast check niet doen omdat het niet mogelijk was om de kleur te checken in gehooverde state. Wel even gekeken naar het kleurcontrast van de niet gehooverde state van de button + de kleur van de tekst in de button. Hieronder zie je dat deze kleuren combinatie alleen voor grote tekst in AA level voldoet. Als je over de button hooverd wordt deze iets donkerder van kleur dus dan is het contrast iets groter.

<img width="400" alt="Screenshot Skyscanner. Uitslag kleur contrast testje" src="https://user-images.githubusercontent.com/112861180/198584403-c728dd33-b45b-4539-bfc9-3022fbfbfbc4.png">





