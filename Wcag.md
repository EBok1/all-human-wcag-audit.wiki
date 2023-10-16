## Lighthouse test 

<img width="1438" alt="Schermafbeelding 2023-10-16 om 12 19 56" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/612b95e3-7306-435c-bf8e-1b756b466627">
<img width="723" alt="Schermafbeelding 2023-10-16 om 12 20 14" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/64b2e347-0d07-4a45-8ee0-450d415324b7">

***


**Problemen:**
- Image elements do not have [alt] attributes

Image elementen die geen alt hebben kunnen worden genegeerd bij het gebruik van bijvoorbeeld een screen reader. Een korte beschrijving zorgt ervoor dat wanneer een screen reader wordt gebruikt de beschrijving hierbij wordt voorgelezen. 
Dit kun je oplossen door een duidelijk beschrijving te geven aan een alt. 

- Links do not have a discernible name

Dit betekend dat de link naam niet zichbaar is bij een screen reader of dat er meerdere links zijn met deze naam. 
Dit kun je oplossen door een naam te geven aan de link. 

- [user-scalable="no"] is used in the meta name="viewport" element or the [maximum-scale] attribute is less than 5

Op deze manier kunnen mensen niet inzoomen op de website of maar een kleine hoeveelheid. Dit is moeilijk voor slechtziende gebruikers die inzoomen om een pagina goed te kunnen zien. 
Dit kun je oplossen door de zoom functie aan te zetten. 

- [aria-hidden="true"] elements contain focusable descendents

Zorgt ervoor dat deze interactieve elementen niet beschikbaar zijn voor mensen met ondersteunende middelen zoals screen readers. 
Dit kun je oplossen door... ???

- Background and foreground colors do not have a sufficient contrast ratio

Het contrast is te klein om de tekst goed te kunnen lezen. 
Dit kun je oplossen door de kleur van je achtergrond of voorgrond aan te passen naar een kleur met een hoger contrast. 

- Heading elements are not in a sequentially-descending order

De headings; h1, h2, h3, h4, enz. lopen niet op volgorde of er wordt een heading overgeslagen. Een goede structuur maakt het makkelijker om te navigeren over de pagina met ondersteunende middelen. 
Dit kun je oplossen door de volgorde van je headings aan te passen, zodat deze weer op volgorde staan en/of er geen overgeslagen worden. 


**Goede uitkomsten:**
- Buttons have an accessible name

De button heeft een duidelijke naam bij gebruik van een screen reader. 

- ARIA IDs are unique

De ARIA ID heeft een unieke waarde waardoor deze niet over het hoofd wordt gezien door ondersteunende middelen.

- Document has a <title> element

De titel geeft de gebruikers van een screen reader een overzicht van de pagina. Gebruikers van een zoekmachine bepalen hiermee of de pagina relevant is voor hun zoekopdracht. 

- Links are distinguishable without relying on color

Links die waarneembaar zijn verbeterd de ervaring voor slechtziende gebruikers. 

- List items (li) are contained within ul, ol or menu parent elements

Screen readers hebben een parent nodig om correct te worden aangekondigd. 


## Test met de hand 
**Keyboard:** 
Tab; kan bij sommige elementen gezien worden, omdat deze van kleur veranderen. Dit is niet te zien bij alle elementen, dus een probleem. 

**Screenreader:**
verschillende images hebben geen alt text, dus ook een probleem voor mensen die een screen reader gebruiken. 

**Interactive elements:**
Je kunt duidelijk zien wanneer je ergens op kan drukken, je pijltje wordt een finger pointer en knoppen veranderen van kleur wanneer je er met je muis overheen 'hovered'. 

**Headings and landmarks:**
Er worden veel div elementen gebruikt wat in code vaak met ander elementen aangegeven zou kunnen worden om de code semantischer te maken. 
De hiërarchie met de headings h1, enz. wordt niet overal in de code goed gebruikt. 