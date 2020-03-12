# Features
Voor deze oefening moesten we in groepjes van 6 studenten alle 8 features onderverdelen. Vervolgens ging iedereen individueel onderzoek doen naar de feature die hem was aangewezen, en zich richten op de volgende punten;

*  Zoek uit welke problemen ze kunnen veroorzaken (verzamel cijfers, meningen, ervaringen)
*  Zoek uit hoe je dit kunt testen (hoe kun je een feature ‘uitzetten’)
*  Vind een aantal sites waar dit ook problemen oplevert (uit je directe omgeving)
*  Beschrijf hoe je dit kan fiksen

Vervolgens hebben wij de volgende poster gemaakt met onze bevindingen;
![Poster Bevindingen Features](/docs/img/PosterFeatures.jpeg)

## 1. Afbeeldingen uitzetten
Zodra ik alle images disable in de devtoolbar van chrome valt het hele concept van de website op de overzichtspagina weg. Ik kan vanaf hier niet meer verder klikken naar een detailpagina doordat de link om de afbeelding staat. Voor de detailpagina geld het zelfde verhaal.

### Oplossing
Het is belangrijk om de afbeeldingen een alt attribute te geven met een goede omschrijving waardoor er ten alle tijden wel te zien is wat er op de plaats had moeten staan. Verder kan ik een element om de afbeelding heen plaatsen waar de link op staat zodat er altijd nog te zien is dat er iets ontbreekt op de pagina. Als ik deze een achtergrond kleur geef is de skeleton van de website zichtbaar. 

Verder zou ik het element waar de image in staat en width en een height geven zodat het UI skeleton niet steeds aanpast zodra er meer content wordt geladen, anders kan dit als vervelend worden ervaren.

![Overzichtspagina Afbeeldingen Disable](/docs/img/afbeeldingDisable.png)

## 2. Custom Fonts uitzetten
Om de custom fonts uit te schakelen heb ik een extensie van Chrome gedownload genaamd Font Blocker;
[Font Blocker](https://chrome.google.com/webstore/detail/font-blocker/knpgaobajhnhgkhhoopjepghknapnikl?hl=nl)

Voor mijn Web App geeft dit niet veel problemen. Ik heb 2 fallback fonts en het huidige font is een Websave font. Zodra ik de Font Blocker activeer worden de titel en subtitel een stukje kleiner. Het verschil is zodanig klein dat ik dit niet als storend ervaar. In principe is alleen de styling bold van het element verwijderd.  Hieronder is het verschil weergegeven;

![Font Blocker Uit](/docs/img/fontBlockerOff.png)
![Font Blocker Aan](/docs/img/fontBlockerOn.png)

### Oplossing
Om dit op te lossen is in dit geval weinig nodig. Het is belangrijk om een fallback font te hebben. Deze is in de code aanwezig. Verder is het belangrijk om jezelf af te vragen of dit custom font daadwerkelijk een goede toevoeging is voor de website. Het komt vaak voor dat het door jou aangegeven font niet in alle browsers wordt weergegeven. Een oplossing is om het font te downloaden waardoor je het kunt meesturen bij het laden van de website.

## 3. Kleur en kleurenblindheid
Voor het testen heb ik een extensie van Chrome gebruikt genaamd Color Blinding; 
[Color Blinding](https://chrome.google.com/webstore/detail/colorblinding/dgbgleaofjainknadoffbjkclicbbgaa/related)

De extensie heeft verschillende opties die je kunt selecteren voor de soorten kleurenblindheid;
![Color Blinding](/docs/img/ColorBlinding.png)

Zodra ik de extensie Color Blinding activeer op de homepage gebeurt er vrij weinig. Ik heb alle verschillende opties uitgeprobeerd, maar er zijn geen veranderingen. Als ik deze zelfde test uitvoer op de detailpagina veranderen de kleuren in het schilderij samen met de achtergrond kleur van het artikel. Ten alle tijden blijft het contrast groot genoeg om duidelijk de verschillen te kunnen zien. 

### Oplossing
Voor nu moet ik vooral zo doorgaan omdat het contrast duidelijk te zien is. Zodra ik in de toekomst meerdere kleuren wil toevoegen is het belangrijk de kleurencombinatie eerst te testen op de volgende website;
[Check my Colours](https://www.checkmycolours.com/)

## 4. Muis en trackpad werkt niet

## 5. Breedband internet uitzetten

## 6. Javascript (volledig)

## 7. Cookies niet accepteren

## 8. LocalStorage doet het niet
