Bij deze deeltaak heb ik een WCAG test uitgevoerd, een met lighthouse en een handmatig. Ik heb hierbij gekeken naar de A11y guidelines en naar een artikel van Rob Dodson over How To Do an Accessibility Review. 
Ik heb er voor gekozen om de [Feestbazaar](https://www.feestbazaar.nl/) website te testen. 

***

## **Lighthouse test** 

<img width="800" alt="Schermafbeelding 2023-10-16 om 12 19 56" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/612b95e3-7306-435c-bf8e-1b756b466627">

<img width="600" alt="Schermafbeelding 2023-10-16 om 12 20 14" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/64b2e347-0d07-4a45-8ee0-450d415324b7">

***

**Failed** 

**Image elements do not have [alt] attributes**

Image elementen die geen alt hebben kunnen worden genegeerd bij het gebruik van bijvoorbeeld een screen reader. Een korte beschrijving zorgt ervoor dat wanneer een screen reader wordt gebruikt de beschrijving hierbij wordt voorgelezen. 
Dit kun je oplossen door een duidelijk beschrijving te geven aan een alt. 

**Links do not have a discernible name**

- De links hebben geen naam. Net als ziende gebruikers moeten schermlezergebruikers weten waar een link naar verwijst. De tekst in de binnenlink biedt deze informatie, maar wordt niet gebruikt als een schermlezer er geen toegang toe heeft. Dit kan opgelost worden door alle links een alt te geven.

Dit betekend dat de link naam niet zichbaar is bij een screen reader of dat er meerdere links zijn met deze naam. 
Dit kun je oplossen door een naam te geven aan de link. 

**[user-scalable="no"] is used in the meta name="viewport" element or the [maximum-scale] attribute is less than 5**

Op deze manier kunnen mensen niet inzoomen op de website of maar een kleine hoeveelheid. Dit is moeilijk voor slechtziende gebruikers die inzoomen om een pagina goed te kunnen zien. 
Dit kun je oplossen door de zoom functie aan te zetten. 

**[aria-hidden="true"] elements contain focusable descendents**

Zorgt ervoor dat deze interactieve elementen niet beschikbaar zijn voor mensen met ondersteunende middelen zoals screen readers. 
Dit kun je oplossen door... ???

**Background and foreground colors do not have a sufficient contrast ratio**

- Achtergrond- en voorgrondkleuren hebben onvoldoende contrastverhouding. Sommige slechtziende mensen ervaren een laag contrast, wat betekent dat er niet veel heldere of donkere gebieden zijn. Tekst die qua luminantie (helderheid) te dicht bij de achtergrond ligt, kan moeilijk leesbaar zijn. Je kunt dit makkelijk oplossen door de kleur te veranderen en gebruik te maken van een color contrast analyzer om zeker te weten dat het contrast nu wel voldoende is.

Het contrast is te klein om de tekst goed te kunnen lezen. 
Dit kun je oplossen door de kleur van je achtergrond of voorgrond aan te passen naar een kleur met een hoger contrast. 

**Heading elements are not in a sequentially-descending order**

- De headings staan niet in een logische volgorde. Headings moeten in een geldige logische volgorde staan, wat betekent dat de elementtags h1 tot en met h6 in een opeenvolgend aflopende volgorde moeten verschijnen. Dit kan worden opgelost door bijvoorbeeld de h4s naar h2s te veranderen, aangezien dat de logische opvolging is van een h1.

De headings; h1, h2, h3, h4, enz. lopen niet op volgorde of er wordt een heading overgeslagen. Een goede structuur maakt het makkelijker om te navigeren over de pagina met ondersteunende middelen. 
Dit kun je oplossen door de volgorde van je headings aan te passen, zodat deze weer op volgorde staan en/of er geen overgeslagen worden. 

***

**Passed**

**Buttons have an accessible name**

De button heeft een duidelijke naam bij gebruik van een screen reader. 

**ARIA IDs are unique**

De ARIA ID heeft een unieke waarde waardoor deze niet over het hoofd wordt gezien door ondersteunende middelen.

**Document has a <title> element**

De titel geeft de gebruikers van een screen reader een overzicht van de pagina. Gebruikers van een zoekmachine bepalen hiermee of de pagina relevant is voor hun zoekopdracht. 

**Links are distinguishable without relying on color**

Links die waarneembaar zijn verbeterd de ervaring voor slechtziende gebruikers. 

**List items (li) are contained within ul, ol or menu parent elements**

Screen readers hebben een parent nodig om correct te worden aangekondigd. 

***

## Test met de hand 
**Keyboard:** 

<img width="835" alt="Schermafbeelding 2023-10-17 om 12 52 11" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/83e55ddc-efca-44e3-93a5-fadef7d2c7a7">

1. Kan bij sommige elementen gezien worden, omdat deze van wit kleur worden. Dit is niet bij alle elementen te zien. Omdat de tekst wit wordt is het slecht leesbaar tegenover de achtergrond. 

<img width="1005" alt="Schermafbeelding 2023-10-17 om 12 59 09" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/cfc0d738-a1e6-44d8-a92f-cd3575efa004">

2. De eerste 4 tabs zijn goed te volgen, daarna zijn deze niet meer zichtbaar bij de icoontjes en gaat de volgorde van Facebook naar Instagram.  

3. Tussen de plaatjes moet je twee keer tappen, dit omdat je op een onzichtbaar element zit. Door deze te verwijderen kun je makkelijker door de website navigeren.  

***

**Screenreader:**

<img width="376" alt="Schermafbeelding 2023-10-17 om 13 09 40" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/9c57b57d-c291-42eb-ae9d-1fa2bafcb422">

De meeste images hebben een duidelijke alt beschrijving behalve de vinkjes onder aan de pagina, hierbij wordt de hele png voorgelezen.  

Er wordt bij een aantal buttons gebruik gemaakt van 'aria-label'. Veel buttons hebben geen 'aria-label' maar een 'class'. 

Alle buttons hebben een 'role'. Deze wordt weer button genoemd dus het is niet duidelijk wat je met de button kan. 

De pagina staat in 'DOM order' want de pagina wordt door de screen reader van boven naar beneden voorgelezen. 

Er wordt gebruik gemaakt van 'aria-hidden: true;' wanneer elemeneten niet zichtbaar zijn op de pagina. Deze worden dan niet voorgelezen. 

***

**Interactive elements:**

<img width="343" alt="Schermafbeelding 2023-10-17 om 14 11 15" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/64374bee-038e-4d28-9672-8936f3e5f60c">

Sommige tekst staat in een andere kleur waardoor het duidelijk is dat je hier op kunt klikken, dit is niet overal zo.  
Je kunt onderscheiden wanneer je ergens op kan drukken en wanneer niet. Dit kun je zien omdat je pijltje een finger pointer wordt en knoppen van kleur veranderen wanneer je er met je muis overheen 'hovered'. 

***

**Headings and landmarks:**
De headings lopen van boven naar beneden; h2, h3, h1, h2, h4. Op deze manier is het moeilijk om over de pagina te navigeren wanneer er gebruik wordt gemaakt van ondersteunende middelen. 