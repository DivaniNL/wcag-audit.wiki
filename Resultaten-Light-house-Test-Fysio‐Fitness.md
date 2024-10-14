# Lighthouse test
Ik heb een lighthouse test gedaan op de website fysiofitness-bergambacht.nl (website van mijn baan in de Fitness).

Deze test komt uit op een score van 83 (Desktop)

## De problemen die hieruitkomen zijn als volgt:

### **Afbeeldingselementen hebben geen [alt] attributen**
Dit betekent dat de afbeeldingen geen alternatieve tekst hebben die beschrijft wat ze zijn. Een alt tag is belangrijk. Als de afbeelding niet geladen kan worden moet er een alternatieve tekst komen te staan. Hier een voorbeeld waar te zien is hoe het wel moet:  
`<img src="./illustratie.jpg" alt="Hier staat een illustratie">`

### **Links hebben geen herkenbare naam**
Dit houdt in dat de links geen duidelijke of beschrijvende tekst bevatten, waardoor het moeilijk is te begrijpen waar ze naartoe leiden.  
Dit is het geval bij sommige icoontjes en het logo in de header. Dit probleemt toont zich omdat e3r geen tekst in het a element staat  
_Oplossing: Dit kan je bijvoorbeeld oplossen met een Aria Label, of door de font size op 0 te zetten en er toch tekst in te plaatsen_

### **Skip link is niet focusbaar**
De link waarnaar je naar content kan scrollen is niet focusbaar. Ik heb in de DOM gekeken maar deze link staat in de head (niet in de header) en is totaal niet zichtbaar. Waarom dit gedaan is, is een vraag waar ik geen antwoord op heb.

### **Achtergrond- en voorgrondkleuren hebben geen voldoende contrastverhouding**
Dit betekent dat het verschil in kleur tussen de tekst (of andere voorgrondelementen) en de achtergrond onvoldoende is, waardoor de tekst moeilijk leesbaar is. Zorg ervoor dat het contrasdt tussen licht en donker (tekst en achtergrond) groot genoeg is.
Lighthouse toont aan dat de volgemnde kleur lichtblauw () niet genoeg verschild van de achtergrond (nu vind ik dat zelf wel meevallen, maargoed Google is de baas!) Zie afbeelding:
![Schermopname (658)](https://github.com/user-attachments/assets/2e214d40-4790-49f8-b6ee-3ab908b47361)



### **Kop-elementen zijn niet in een sequentieel afdalende volgorde**
Dit houdt in dat de koppen (zoals `<h1>`, `<h2>`,`<h3>`, enzovoort) niet in de juiste volgorde zijn genest.
Hoe moet dit wel? Zorg ervoor dat je van boven naar onder in je dom aflopende headings hebt. Per section wordt dit een soort van ge "reset".
Wil je meer H2's in je section? Maak hiervan dan div's met een class "h2". En style deze in je styles.

## De volgende elementen zijn door de test heen gekomen:

### **[aria-*] attributen komen overeen met hun rollen**
Zorg ervoor dat de ARIA-attributen die je gebruikt kloppen bij wat voor soort element het is. Bijvoorbeeld, een knop moet de juiste ARIA-rol en bijbehorende eigenschappen hebben.

### **[aria-hidden="true"] is niet aanwezig op het <body> element van het document**
Gebruik aria-hidden="true" niet voor het hele body-element. Dat maakt het lastig voor schermlezers om te begrijpen wat er op de pagina staat.

### **[role]s hebben alle vereiste [aria-*] attributen**
Als je een ARIA-rol gebruikt, vergeet dan niet om ook de benodigde ARIA-attributen toe te voegen. Bijvoorbeeld, als je een slider hebt, moeten er attributen zijn voor de huidige waarde, minimum en maximum.

### **[aria-*] attributen hebben geldige waarden**
Zorg ervoor dat de waarden die je voor ARIA-attributen gebruikt kloppen. Bijvoorbeeld, aria-hidden="true" is goed, maar iets als aria-hidden="ja" is dat niet.

### **[aria-*] attributen zijn geldig en niet verkeerd gespeld**
Let op dat je ARIA-attributen goed spelt en dat je alleen de juiste gebruikt.

### **[user-scalable="no"] wordt niet gebruikt in het <meta name="viewport"> element en het [maximum-scale] attribuut is niet minder dan 5**
Vermijd het om inzoomen op de pagina uit te schakelen. Gebruikers moeten de mogelijkheid hebben om in en uit te zoomen.

### **Knop-, link-, en menu-item elementen hebben toegankelijke namen**
Zorg ervoor dat knoppen en links duidelijke namen hebben, zodat iedereen weet wat ze doen.

### **ARIA-attributen worden gebruikt zoals gespecificeerd voor de rol van het element**
Gebruik ARIA-attributen op de manier zoals dat bedoeld is voor elk element. Een knop moet bijvoorbeeld geen aria-checked hebben, omdat dat niet van toepassing is.

### **[aria-hidden="true"] elementen bevatten geen focusbare afstammelingen**
Als je iets verbergt met aria-hidden="true", zorg dan dat de dingen daarin niet met de tab-toets kunnen worden geselecteerd. Dat zou verwarrend zijn.

### **Elementen gebruiken alleen toegestane ARIA-attributen**
Gebruik ARIA-attributen alleen op de elementen waarvoor ze bedoeld zijn. Bijvoorbeeld, gebruik aria-expanded alleen op dingen die uitklapbaar zijn.

### **[role] waarden zijn geldig**
Zorg ervoor dat de waarde van het role-attribuut juist is. Een geldige rol is bijvoorbeeld button, maar iets als mycustomrole is dat niet.

### **Het document heeft een <title> element**
Vergeet niet om een <title>-element toe te voegen aan je HTML-document. Dat is belangrijk voor browsers en schermlezers.

### **Het `<html>` element heeft een [lang] attribuut**
Vergeet niet om een lang-attribuut toe te voegen aan het <html>-element, zodat het duidelijk is in welke taal de pagina is geschreven.

### **Het <html> element heeft een geldige waarde voor zijn [lang] attribuut**
Zorg ervoor dat de waarde van het lang-attribuut geldig is, zoals lang="nl" voor Nederlands.

### **Lijsten bevatten alleen `<li>` elementen en scriptsupport elementen (<script> en <template>)**
In lijsten mogen alleen lijstitems (`<li>`) staan, samen met eventuele scripts die nodig zijn.

### **Lijstitems (`<li>`) zijn opgenomen in `<ul>`, `<ol>` of `<menu>` ouder elementen**
Zorg ervoor dat je lijstitems altijd binnen een geldige lijst staan, zoals een `<ul>`, `<ol>` of `<menu>`.

### **Geen enkel element heeft een [tabindex] waarde groter dan 0**
Gebruik geen tabindex-waarden die groter zijn dan 0, want dat kan de focusvolgorde verwarren.

### **Aanraakdoelen hebben voldoende grootte en tussenruimte**
Zorg ervoor dat knoppen en andere klikbare dingen groot genoeg zijn en genoeg ruimte hebben, zodat ze makkelijk te raken zijn op een touchscreen.

### **ARIA-rollen worden alleen gebruikt op compatibele elementen**
Gebruik ARIA-rollen alleen op elementen die die rollen kunnen hebben. Een rol zoals button moet bijvoorbeeld niet op een div staan.

### **Verouderde ARIA-rollen werden niet gebruikt**
Gebruik geen verouderde ARIA-rollen. Die zijn niet meer relevant en kunnen verwarring veroorzaken.

### **Afbeeldingselementen hebben geen [alt] attributen met overbodige tekst**
Zorg ervoor dat het alt-attribuut van afbeeldingen niet herhalend is. Het moet beschrijvend zijn, maar niet simpelweg de tekst herhalen die al zichtbaar is op de pagina.