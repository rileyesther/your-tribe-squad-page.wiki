We hebben code gemaakt voor drie verschillende soort aspecten. We hebben namelijk een taakbalk gemaakt, een “view all”-pagina en natuurlijk het spel met kaarten. 

Allereerst de taakbalk. Deze hebben we gemaakt aan de hand van het nav element. Vervolgens kreeg deze een rand en werd de opacity verminderd om het contrast tussen de taakbalk en de achtergrond te verminderen. De kleur van de taakbalk werd zwart omdat we niet te veel aandacht wilden afnemen van de kaarten.

Vervolgens de “view-all” pagina. Deze pagina wilden we maken zodat je ook een soort overzicht hebt van alle kaarten bij elkaar. Met de kaarten kan je natuurlijk ook de visitekaartjes zien, maar telkens maar een tegelijk. De view-all pagina is gemaakt in de vorm van blokjes die onder elkaar staan. We hebben gezien de grootte van de visitekaartjes ervoor gekozen om deze in rijen van drie naast elkaar te zetten. 
Aan de hand van <a> links in de code hebben we er vervolgens voor gezorgd dat als je naar de html van het visitekaartje zelf gaat. 

Ten slotte zijn we begonnen met het maken van het spel met kaarten. Hierbij was het de bedoeling dat er om de beurt een kaart 'op tafel' zou komen met een link naar een visitekaartje. Helaas lukte het ons niet om de kaartjes allemaal op elkaar te krijgen. Met man en macht hebben we het geprobeerd, maar het bleek buiten onze expertise te liggen. 


### Anne

Ik heb mij vooral beziggehouden met de code van de view-all page en de responsiveness van onze website. Met **media-queries** heb ik ervoor gezorgd dat de website op elk scherm er goed uitziet.

![Schermafbeelding 2023-09-22 112535](https://github.com/rileyesther/your-tribe-squad-page/assets/144004647/5aab5b2b-6edf-43b3-a5b0-deada334d6f6)

Hoewel het het beste is om van klein naar groot te werken, heb ik toch gekozen om met max-width te werken, van groot naar klein dus, omdat wij het ontwerp als eerst gemaakt hadden voor een groter scherm.
Ik heb in totaal gebruik gemaakt van 5 media queries, waarvan de onderste (niet te zien in het screenshot) maar nodig is voor een paar hele smalle schermen. 

Bij de bovenste media query zorg ik ervoor dat als 3 kaartjes naast elkaar te veel wordt voor het scherm, dat ze wrappen en in 2 kolommen komen in plaats van 3. 

Bij de tweede media query geef ik aan dat als het scherm kleiner is dan 600px, dat de linker en rechter margin weggehaald wordt, omdat dat in dit geval voor overflow zorgde.

Bij de derde media query is het nodig dat de tekst in de header kleiner wordt, omdat het anders niet meer naast elkaar past en gaat wrappen.

Tot slot bij de laatste media query wil ik dat de tekst van de naam én de nav kleiner wordt, omdat het anders niet meer naast elkaar past. 
