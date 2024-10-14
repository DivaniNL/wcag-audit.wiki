# Lighthouse test
Ik heb een lighthouse test gedaan op de website fysiofitness-bergambacht.nl (website van mijn baan in de Fitness).

Deze test komt uit op een score van 83 (Desktop)

## De problemen die hieruitkomen zijn als volgt:

* Image elements do not have [alt] attributes
* Links do not have a discernible name
* Skip links are not focusable.
* Background and foreground colors do not have a sufficient contrast ratio.
* Heading elements are not in a sequentially-descending order

## De volgende elementen zijn door de test heen gekomen:

**[aria-*] attributen komen overeen met hun rollen**
Zorg ervoor dat de ARIA-attributen die je gebruikt kloppen bij wat voor soort element het is. Bijvoorbeeld, een knop moet de juiste ARIA-rol en bijbehorende eigenschappen hebben.

**[aria-hidden="true"] is niet aanwezig op het <body> element van het document**
Gebruik aria-hidden="true" niet voor het hele body-element. Dat maakt het lastig voor schermlezers om te begrijpen wat er op de pagina staat.

**[role]s hebben alle vereiste [aria-*] attributen**
Als je een ARIA-rol gebruikt, vergeet dan niet om ook de benodigde ARIA-attributen toe te voegen. Bijvoorbeeld, als je een slider hebt, moeten er attributen zijn voor de huidige waarde, minimum en maximum.

**[aria-*] attributen hebben geldige waarden**
Zorg ervoor dat de waarden die je voor ARIA-attributen gebruikt kloppen. Bijvoorbeeld, aria-hidden="true" is goed, maar iets als aria-hidden="ja" is dat niet.

**[aria-*] attributen zijn geldig en niet verkeerd gespeld**
Let op dat je ARIA-attributen goed spelt en dat je alleen de juiste gebruikt.

**[user-scalable="no"] wordt niet gebruikt in het <meta name="viewport"> element en het [maximum-scale] attribuut is niet minder dan 5**
Vermijd het om inzoomen op de pagina uit te schakelen. Gebruikers moeten de mogelijkheid hebben om in en uit te zoomen.

**Knop-, link-, en menu-item elementen hebben toegankelijke namen**
Zorg ervoor dat knoppen en links duidelijke namen hebben, zodat iedereen weet wat ze doen.

**ARIA-attributen worden gebruikt zoals gespecificeerd voor de rol van het element**
Gebruik ARIA-attributen op de manier zoals dat bedoeld is voor elk element. Een knop moet bijvoorbeeld geen aria-checked hebben, omdat dat niet van toepassing is.

**[aria-hidden="true"] elementen bevatten geen focusbare afstammelingen**
Als je iets verbergt met aria-hidden="true", zorg dan dat de dingen daarin niet met de tab-toets kunnen worden geselecteerd. Dat zou verwarrend zijn.

**Elementen gebruiken alleen toegestane ARIA-attributen**
Gebruik ARIA-attributen alleen op de elementen waarvoor ze bedoeld zijn. Bijvoorbeeld, gebruik aria-expanded alleen op dingen die uitklapbaar zijn.

**[role] waarden zijn geldig**
Zorg ervoor dat de waarde van het role-attribuut juist is. Een geldige rol is bijvoorbeeld button, maar iets als mycustomrole is dat niet.

**Het document heeft een <title> element**
Vergeet niet om een <title>-element toe te voegen aan je HTML-document. Dat is belangrijk voor browsers en schermlezers.

**Het <html> element heeft een [lang] attribuut**
Vergeet niet om een lang-attribuut toe te voegen aan het <html>-element, zodat het duidelijk is in welke taal de pagina is geschreven.

**Het <html> element heeft een geldige waarde voor zijn [lang] attribuut**
Zorg ervoor dat de waarde van het lang-attribuut geldig is, zoals lang="nl" voor Nederlands.

**Lijsten bevatten alleen <li> elementen en scriptsupport elementen (<script> en <template>)**
In lijsten mogen alleen lijstitems (<li>) staan, samen met eventuele scripts die nodig zijn.

**Lijstitems (<li>) zijn opgenomen in <ul>, <ol> of <menu> ouder elementen**
Zorg ervoor dat je lijstitems altijd binnen een geldige lijst staan, zoals een <ul>, <ol> of <menu>.

**Geen enkel element heeft een [tabindex] waarde groter dan 0**
Gebruik geen tabindex-waarden die groter zijn dan 0, want dat kan de focusvolgorde verwarren.

**Aanraakdoelen hebben voldoende grootte en tussenruimte**
Zorg ervoor dat knoppen en andere klikbare dingen groot genoeg zijn en genoeg ruimte hebben, zodat ze makkelijk te raken zijn op een touchscreen.

**ARIA-rollen worden alleen gebruikt op compatibele elementen**
Gebruik ARIA-rollen alleen op elementen die die rollen kunnen hebben. Een rol zoals button moet bijvoorbeeld niet op een div staan.

**Verouderde ARIA-rollen werden niet gebruikt**
Gebruik geen verouderde ARIA-rollen. Die zijn niet meer relevant en kunnen verwarring veroorzaken.

**Afbeeldingselementen hebben geen [alt] attributen met overbodige tekst**
Zorg ervoor dat het alt-attribuut van afbeeldingen niet herhalend is. Het moet beschrijvend zijn, maar niet simpelweg de tekst herhalen die al zichtbaar is op de pagina.