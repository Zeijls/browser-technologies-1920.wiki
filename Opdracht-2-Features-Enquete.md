# Features
Na het maken van opdracht 2 heb ik opnieuw de 8 features getest op mijn website, dit is eruit gekomen.

## 1. Afbeeldingen uitzetten
Zodra ik alle images disable in de devtoolbar van chrome gebeurd er niets. Er zitten geen afbeeldingen in de enquete.

### Oplossing
Er is geen oplossing nodig. Het is wel belangrijk om de afbeeldingen altijd een alt attribute te geven met een goede omschrijving waardoor er ten alle tijden wel te zien is wat er ontbreekt. Verder zou ik het element waar de image in staat en width en een height geven zodat het UI skeleton niet steeds aanpast zodra er meer content wordt geladen, anders kan dit als vervelend worden ervaren.

## 2. Custom Fonts uitzetten
Om de custom fonts uit te schakelen heb ik een extensie van Chrome gedownload genaamd Font Blocker;
[Font Blocker](https://chrome.google.com/webstore/detail/font-blocker/knpgaobajhnhgkhhoopjepghknapnikl?hl=nl)

Voor mijn website geeft dit niet veel problemen. Ik heb 2 fallback fonts en het huidige font is een Websave font. Zodra ik de Font Blocker activeer worden de titel en subtitel een stukje kleiner. Het verschil is zodanig klein dat ik dit niet storend vind.

### Oplossing
Om dit op te lossen is in dit geval weinig nodig. Het is belangrijk om een fallback font te hebben. Deze is in de code aanwezig. Verder is het belangrijk om jezelf af te vragen of dit custom font daadwerkelijk een goede toevoeging is voor de website. Het komt vaak voor dat het door jou aangegeven font niet in alle browsers wordt weergegeven. Een oplossing is om het font te downloaden waardoor je het kunt meesturen bij het laden van de website.

## 3. Kleur en kleurenblindheid
Voor het testen heb ik een extensie van Chrome gebruikt genaamd Color Blinding; 
[Color Blinding](https://chrome.google.com/webstore/detail/colorblinding/dgbgleaofjainknadoffbjkclicbbgaa/related)

De extensie heeft verschillende opties die je kunt selecteren voor de soorten kleurenblindheid;
<img width="1389" alt="Screenshot 2020-03-31 at 08 49 40" src="https://user-images.githubusercontent.com/45422060/77997540-e45a4600-732f-11ea-9f6c-82fcd8cb3f15.png">

Zodra ik de extensie Color Blinding activeer op de homepage gebeurt er vrij weinig. Ik heb alle verschillende opties uitgeprobeerd, alleen de kleuren veranderen. Het contrast blijft groot genoeg om de teksten te lezen. 

### Oplossing
Voor nu moet ik vooral zo doorgaan omdat het contrast duidelijk te zien is. Zodra ik in de toekomst meerdere kleuren wil toevoegen is het belangrijk de kleurencombinatie eerst te testen op de volgende website;
[Check my Colours](https://www.checkmycolours.com/)

## 4. Muis en trackpad werkt niet
Op dit moment werkt de website erg goed zonder muis en trackpad. Bij de enquete tabt de gebruiker eerst door alle vragen voordat hij kan opslaan of resetten. Dit vond ik logischer dan andersom.

### Oplossing
Voor nu hoef ik hier geen oplossing voor te bedenken, is goed uitgewerkt.

## 5. Breedband internet uitzetten
Om sloom internet in te stellen in de website ga je naar inspecteren > network > online en selecteer je slow 3G.
Zodra ik het slow 3G activeer zie ik sommige input fields nog verplaatsen. Verder werkt de website bijna even snel  en merk ik weinig verschil.

### Oplossing
Ik kan nog een oplossing bedenken voor het inladen van de input fields. Het is natuurlijk niet de bedoeling dat je kunt zien hoe de website op de achtergrond werkt.

## 6. Javascript (volledig)
De javascript uitzetten doe je door in de devtool bar van Chrome > javascript disable. 
Zodra ik de javascript van de website volledig uitzet werkt alles nog naar behoren. Alleen de reset button niet, wat logisch is. Het automatisch opslaan in local storage werkt niet, maar daaar is de save button voor als fallback. 

## 7. LocalStorage en Cookies uitschakelen
Door de cookies uit te schakelen wordt direct ook de local storage uitgeschakelt. Dit door je door in de devtoolbar van Chrome > disable cookies.

Het automatisch opslaan van de waardes die zijn ingevuld in het formulier werkt niet meer, hier is de fallback savebutton voor. 





