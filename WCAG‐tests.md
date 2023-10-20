Bij deze deeltaak heb ik een WCAG test uitgevoerd, een met lighthouse en een handmatig. Ik heb hierbij gebruik gemaakt van de A11y guidelines en een artikel van Rob Dodson over How To Do an Accessibility Review. 
Ik heb er voor gekozen om de [Feestbazaar](https://www.feestbazaar.nl/) website te testen. 

***

## **Lighthouse test** 

<img width="800" alt="Schermafbeelding 2023-10-16 om 12 19 56" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/612b95e3-7306-435c-bf8e-1b756b466627">

<img width="600" alt="Schermafbeelding 2023-10-16 om 12 20 14" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/64b2e347-0d07-4a45-8ee0-450d415324b7">

***

**Failed** 

**Image elements do not have [alt] attributes**

Afbeeldingselementen zonder een "alt"-attribuut kunnen worden overgeslagen wanneer bijvoorbeeld een screenreader wordt gebruikt. Een beknopte beschrijving zorgt ervoor dat de screenreader deze beschrijving kan voorlezen wanneer deze de afbeelding tegenkomt.

Dit probleem kan worden opgelost door een heldere beschrijving toe te voegen aan het "alt"-attribuut van de afbeelding.

**Links do not have a discernible name**

In deze situatie zijn de links niet van een herkenbare naam voorzien. Net als bij gebruikers die visueel kunnen waarnemen, is het voor gebruikers van screenreaders belangrijk om te weten waar een bepaalde link naar verwijst. Een duidelijke naam of beschrijving van de link is van belang voor de toegankelijkheid van de website.

Dit probleem kan worden opgelost door de links te voorzien van "alt attributes." Deze attributen geven een beschrijving van de link en zorgen ervoor dat gebruikers van screenreaders begrijpen waar de link naartoe leidt. Het toepassen van deze "alt-attributen" is een belangrijke stap om ervoor te zorgen dat de website voor alle gebruikers, ongeacht hun beperkingen, bruikbaar en begrijpelijk is.

**[user-scalable="no"] is used in the meta name="viewport" element or the [maximum-scale] attribute is less than 5**

Op deze manier kunnen mensen niet inzoomen op de website of maar een kleine hoeveelheid. Dit is moeilijk voor slechtziende gebruikers die inzoomen om een pagina goed te kunnen zien. 
Dit kun je oplossen door de zoom functie aan te zetten. 

Op deze manier wordt de mogelijkheid om in te zoomen op de website beperkt. Dit kan problematisch zijn voor gebruikers met een verminderd gezichtsvermogen, omdat zij vaak afhankelijk zijn van inzoomen om de inhoud van een webpagina duidelijk te kunnen zien.

Om dit op te lossen, kan men de zoomfunctie inschakelen. Hierdoor krijgen gebruikers de mogelijkheid om de mate van inzoomen aan te passen aan hun behoeften. Dit is vooral van belang voor diegenen die afhankelijk zijn van vergroting om toegang te krijgen tot de informatie op de website. 

**[aria-hidden="true"] elements contain focusable descendents**

Kan problemen veroorzaken voor gebruikers die afhankelijk zijn van ondersteunende technologieën zoals screenreaders. Dit komt doordat "[aria-hidden="true"]" aangeeft dat het element onzichtbaar moet zijn voor hulpmiddelen zoals screenreaders, maar als er focusbare elementen binnenin zitten, kan de screenreader deze toch detecteren, wat verwarrend kan zijn voor de gebruiker.

Dit kun je oplossen door focusbare elementen uit de "[aria-hidden="true"]"-container te verplaatsen naar een locatie die wel zichtbaar is of overweeg om "[aria-hidden]" elementen te verwijderen. 

**Background and foreground colors do not have a sufficient contrast ratio**

De kleurcontrastverhouding tussen de achtergrond- en voorgrondkleuren is momenteel onvoldoende. Dit kan problemen veroorzaken voor slechtziende personen, omdat tekst die te weinig verschilt in helderheid van de achtergrond moeilijk leesbaar is.

Een eenvoudige oplossing voor dit probleem is het aanpassen van de kleuren, zodat er een voldoende contrast ontstaat. Het is handig om een color contrast analyzer-tool te gebruiken om te controleren of het nieuwe kleurcontrast voldoet aan de toegankelijkheidsnormen.

**Heading elements are not in a sequentially-descending order**

De huidige volgorde van de headings op de pagina is niet logisch geordend. Een goede structuur is van groot belang om de navigatie op de pagina te vergemakkelijken, met name voor gebruikers die afhankelijk zijn van ondersteunende hulpmiddelen.

Dit probleem kan worden opgelost door de volgorde van de headings aan te passen, zodat deze weer in de juiste volgorde staan en er geen headings worden overgeslagen. Het is van belang om een hiërarchische structuur te creëren waarbij de headings op een natuurlijke en begrijpelijke wijze de inhoud van de pagina organiseren. 

***

**Passed**

**Buttons have an accessible name**

De button heeft een duidelijke omschrijving bij gebruik van een screen reader. 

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

<img width="600" alt="Schermafbeelding 2023-10-17 om 12 52 11" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/83e55ddc-efca-44e3-93a5-fadef7d2c7a7">

1. Een zichtbare focusstijl is belangrijk voor de toegankelijkheid, omdat deze gebruikers in staat stelt om duidelijk te zien welk element de focus heeft wanneer ze met behulp van het toetsenbord door de website navigeren. Bij sommige elementen is dit zichtbaar door een witte lijn onder de tekst. Bij veel elementen is dit niet zichtbaar. 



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