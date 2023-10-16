## Lighthouse test 

<img width="1438" alt="Schermafbeelding 2023-10-16 om 12 19 56" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/612b95e3-7306-435c-bf8e-1b756b466627">
<img width="723" alt="Schermafbeelding 2023-10-16 om 12 20 14" src="https://github.com/EBok1/all-human-wcag-audit/assets/144004887/64b2e347-0d07-4a45-8ee0-450d415324b7">


Problemen:
- Image elements do not have [alt] attributes

Image elementen die geen alt hebben kunnen worden genegeerd bij het gebruik van bijvoorbeeld een screenreader. Een korte beschrijving zorgt ervoor dat wanneer een screenreader wordt gebruikt de beschrijving hierbij wordt voorgelezen. 

- Links do not have a discernible name



- [user-scalable="no"] is used in the meta name="viewport" element or the [maximum-scale] attribute is less than 5
- [aria-hidden="true"] elements contain focusable descendents
- Background and foreground colors do not have a sufficient contrast ratio
- Heading elements are not in a sequentially-descending order

Goede uitkomsten: 
- Buttons have an accessible name
- ARIA IDs are unique
- Document has a <title> element
- Links are distinguishable without relying on color
- List items (li) are contained within ul, ol or menu parent elements


## Test met de hand 