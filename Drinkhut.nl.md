## 1. Performance test & Internet snelheid
![Screenshot 2024-04-16 143153](https://github.com/RubenErhardt/break-the-web/assets/144007147/b1bb73d5-fef4-4d3e-9482-9e1a2fa6848b)

### Welke issues komen uit deze test?
1. Avoid large layout shifts, Een "layout shift" treedt op wanneer de inhoud van een webpagina onverwacht verschuift tijdens het laden of tijdens de interactie van de gebruiker. Dit kan erg vervelend zijn voor gebruikers, vooral als ze proberen te klikken op een knop of een stuk tekst willen lezen dat plotseling van positie verandert. Dit kun je doen door ervoor te zorgen dat de afmetingen van afbeeldingen en video's worden gespecificeerd. 

2. LCP 1780ms betekent dat het grootste contentelement op de webpagina ongeveer 1,78 seconden na het begin van het laden volledig is geladen en weergegeven voor de gebruiker. Over het algemeen wordt een LCP van minder dan 2,5 seconden als goed beschouwd voor een optimale gebruikerservaring dus het valt mee.

3. Reduce unused JavaScript, spreekt voor zich. 

4. Eliminate render-blocking resources. Render-blocking bronnen zijn vaak CSS- en JavaScript-bestanden die het renderen van de pagina vertragen omdat de browser deze bestanden moet laden en verwerken voordat hij verder kan gaan met het renderen van de pagina-inhoud. Dit kan leiden tot vertragingen in de laadtijd en een slechtere gebruikerservaring.

5. Preconnect to required origins Potential savings of 100 ms, Preconnect is een HTML-element dat de browser vertelt om alvast verbinding te maken met specifieke serverorigins voordat bronnen daadwerkelijk worden aangevraagd.

### Mobile 
![Screenshot 2024-04-16 144452](https://github.com/RubenErhardt/break-the-web/assets/144007147/6d0a503d-f608-40da-a332-881cdb7e3b91)

Ik zie veel issues die hetzelfde zijn, maar veel groter. Kijk bijvoorbeeld naar de LCP, die geeft aan dat de LCP 
Largest Contentful Paint element 8,040 ms is. Dit duurt dus 8s om in te laden, ipv 1800ms. Dit verschil is heel groot. 

Ook de render-blocking resources is veel hoger op mobiel en wat mij ook opviel is dat er meer unused CSS is op mobiel dan op desktop. 

Het enige wat echt anders was, was de Defer offscreen images ten opzichte van de desktop lighthouse test. is waarbij je niet-essentiële afbeeldingen kunt uitstellen tot ze binnen het zichtbare gebied van de gebruiker komen Wanneer een webpagina wordt geladen, worden vaak alle afbeeldingen op de pagina geladen, zelfs als ze buiten het zichtbare gedeelte van de gebruiker staan. Dit kan de laadtijd van de pagina vertragen
Gebruik het loading attribuut: Het HTML loading attribuut is een native manier om lazy loading in te schakelen voor afbeeldingen en iframes. Door het toevoegen van loading="lazy" aan de <img> tag, geef je aan dat de browser de afbeelding pas moet laden wanneer deze binnen het zichtbare gebied van de gebruiker komt.

## 2. Afbeeldingen
De website zonder afbeelding zou nog prima te gebruiken zijn. Het zorgt er wel voor dat bepaalde elementen door elkaar gaan staan, dat kan je hier zien: 
![Screenshot 2024-04-16 145918](https://github.com/RubenErhardt/break-the-web/assets/144007147/eeb3980b-c612-412e-b795-d148dda58b4e)

## 3. Custom fonts/icon fonts
Ik zocht een manier waarop ik dit makkelijk kon testen. Ik vond een extensie ![Screenshot 2024-04-16 150442](https://github.com/RubenErhardt/break-the-web/assets/144007147/9372a0af-e9e0-4ed9-bb18-89a82b4211ad)

Er veranderen een paar kleine dingetjes wanneer ik costom fonts/icon fonts uitzet, dingen zoals een winkelwagentje zijn niet meer zichtbaar, maar dit zijn kleine dingetjes, over het algemeen is de website nog heel goed bruikbaar. 
### AAN
![Screenshot 2024-04-16 150758](https://github.com/RubenErhardt/break-the-web/assets/144007147/223453f1-2a8a-4af8-a1cc-0dc5be1879ec)
### UIT
![Screenshot 2024-04-16 150812](https://github.com/RubenErhardt/break-the-web/assets/144007147/cf027aa1-8cf4-4a43-8166-d8e3987dace5)


## 4. Kleur & kleurenblindheid
### "Color Contrast Checker" van WAVE
https://wave.webaim.org/report#/https://www.drinkhut.nl
Er zijn aardig wat contrast errors uit deze kleurentest gekomen

### Colorblinding" extensie 

#### Note
Kleurenblindheid eigenlijk iemand laten testen die kleurenblind is..... 
5. Muis/Trackpad
6. JavaScript (volledig)
7. Content/Ad blockers