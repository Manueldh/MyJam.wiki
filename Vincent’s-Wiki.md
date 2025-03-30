# Week 3

Hier zijn we, voor mijn gevoel, echt begonnen aan het project. Na oude en nieuwe theorie geleerd te hebben voor twee weken door middel van oefeningen hebben we teams gemaakt. En zijn direct daarna aan de slag gegaan met het bedenken van een goede matching applicatie. Zo hebben we enkele methodes gebruikt, ieder heeft ideeen ingebracht en zijn zo uitgekomen met het idee van een website die helpt bij het vinden van muziek om zelf te leren op basis van voorkeuren en eigen muzikale ervaringen. Zo zijn we dus al bezig geweest met de competenties Samen ontwerpen, verbeelden en conceptualiseren en eigenlijk ook wel georganiseerd en professioneel ontwerpen.

Later in de week hebben we de taken meer opgesplitst, zo zijn andere begonnen met een basis neerzetten van onze server, en zijn we aan de slag gegaan met schermen ontwerpen, ik zelf heb me uiteindelijk gefocust op een passend logo maken, daarbij eerst onderzoek gedaan naar wat allemaal mogelijk is en passend zou zijn bij ons idee. Daarna aan de slag gegaan een meerdere variaties op gemaakt, om uiteindelijk met overleg van het team een keuze te maken voor ons logo. Hierbij komt bijvoorbeeld vakkundig en onderzoekend ontwerpen kijken, maar ook evalueren, of de juiste keuzes gemaakt zijn en wat er te veranderen is.

<img src="https://github.com/user-attachments/assets/3d805f51-bb72-4944-b32e-18a817c9113f" width="300"> 

Dit zijn de variaties waarmee ik kwam waaruit we uiteindelijk ons logo uit hebben gekozen.

<img src="https://github.com/user-attachments/assets/4861fbec-8d91-4475-b603-0579f96681c7" width="300"> 

En hier wat elementen die ik gemaakt had voor het ontwerp.


# Week 4

In deze week zijn we verder gegaan op ons ontwerp, de schermen meer uitgewerkt en een meer definitief opzet gemaakt. Ik heb me onder andere nog bezig gehouden met een nieuw ontwerp voor de moeilijkheid. We hadden in het ontwerp er sterren voor, dus van makkelijkst (1 ster) naar moeilijkst (5 sterren
). Dit gaf echter wel een beetje het gevoel alsof het een beoordeling was in plaats van een moeilijkheid graad. Dit kan ook wel vallen onder vakkundig en onderzoekend ontwerpen. Opzoek naar details die niet helemaal kloppen en niet het juiste gevoel of idee geven, en die maken zodat het duidelijk en beter eruit ziet.

<img src="https://github.com/user-attachments/assets/758253fe-aa03-432a-95fd-4d5498910f86" width="500">

Een paar van de variaties die ik gemaakt heb.

Ook ben ik aan de slag gegaan met het menu bovenaan de pagina, de main navbar. De basis html uitgebreid en geoptimaliseerd en basis css toegevoegd, hier verder nog geen complicaties toegevoegd. Ook meteen aan responsiveness gewerkt, hier kwamen een paar uitdagingen bij kijken, vooral bij het soepel laten lopen van de animaties bij de overgangen tussen lange en korte navbar.

<img src="https://github.com/user-attachments/assets/2440510e-19d6-4381-9c43-8d3d31e519bb" width="800">

<img src="https://github.com/user-attachments/assets/051f52e4-f29b-42d7-a23a-0200fa295775" width="400">

Heb transform scale gebruikt voor het soepel laten verdwijnen van de elementen, in combinatie met opacity. Alleen de iconen bleven nog over. Deze ook wat groter geschaald. In eerste instantie kwamen de iconen niet op de juiste positie, dit omdat de verdwenen element er wel nog waren, alleen onzichtbaar, dus stonden nog in de weg. Dit opgelost met position absolute. Had wel nog dat de iconen, die space evenly kregen, meteen oversprongen bij de overgang. Dit soepel krijgen heeft toch even geduurd. Uiteindelijk heb ik afstanden gemeten, en een procent van width gemeten, toen met keyframes geregeld dat ze soepel de ruimte innemen die ze krijgen bij de korte navbar. Heb de animatie niet kunnen regelen voor de overgang naar lange navbar, maar dat valt minder op.

# Week 5

Hier ben ik begonnen aan de resultaten pagina, met de filter en sorteer opties. Eerst de basis opzet in de html gemaakt, toen per onderdeel de css. Om de checkboxes te stylen zoals we wouden moest eerst alle standaard opmaak eraf gehaald worden, niet veel problemen daarmee gelukkig, alleen dat ik ze even niet de juiste formaat kreeg, bleek dat er stylen van andere pagina's het aan het beïnvloeden waren. 
Ook hier zat er wat uitdaging in het animeren van alles, maar uiteindelijk niet heel veel problemen mee gehad, behalve dan het select menu voor het sorteren, deze helemaal krijgen zoals gewenst is niet helemaal gelukt. Zo bleef er een border wanneer die uitgeklapt was. Ook het pijltje omlaag ernaast animeren had niet heel veel succes, wel gelukt om deze om te laten draaien, maar kon niet duidelijk krijgen wanneer het select menu open of dicht was, dus soms ging het pijltje dan de verkeerde kant op staan. Veel geprobeerd waaronder functies met focus en blur.

<img src="https://github.com/user-attachments/assets/26e83e2f-7bec-4e52-b637-2b870428d8d0" width="400">

Hier is het select menu voor sorteren te zien, met onder andere de border die ik niet weg kreeg.

Verder was het ook wel een uitdaging om de geselecteerde filters boven aan de pagina te zetten, daar was redelijk wat js voor nodig.

<img src="https://github.com/user-attachments/assets/daeb938c-0de3-433d-8493-46e470f0d512" width="500">

Eerst vaststellen waar de geselecteerde filters moeten komen en wat de filter checkboxen zijn. En dan zorgen dat elke word gecheckt of die geselecteerd is en dan een actie uitvoeren.

<img src="https://github.com/user-attachments/assets/fcadf20d-4322-4deb-bff8-a5d03b4db975" width="800">

Dan zorgen dat er een geselecteerde filter element word aangemaakt en die ook in de juiste tags genest worden, dus op de juiste plaats komen, maar natuurlijk ook met de juiste benaming. En ook zorgen dat deze weer verwijderd word.
Dit ging allemaal nog redelijk soepel, maar toen bleek dat wanneer je de pagina refreshed, dat de checkboxen geselecteerd bleven, maar dat de geselecteerde filters boven aan de pagina verdwenen.

<img src="https://github.com/user-attachments/assets/f39190b5-b9a8-4c34-b9cf-53c5d377e3e1" width="400">

Dus toen uiteindelijk dit nog toegevoegd, om telkens bij het herladen te checken welke filter checkboxen geselecteerd zijn en dan de geselecteerde filters weer toe te voegen. Wat nu wel gebeurt is dat de geselecteerde filter herordend worden. Eerst staan ze in de volgorde dat je de filters hebt geselecteerd, maar na de pagina refreshen staan ze in volgorde van de filters (boven naar onder).

# Week 6

In deze week eerlijk gezegd ook best druk met de special 3D bezig geweest. Maar daarnaast vooral de code geoptimaliseerd hier en daar, waaronder de menu balk een position fixed gegeven in plaats van sticky, daarbij nog een container tag toegevoegd en de css wat aangepast, anders trede de menu balk buiten het scherm. Ook gezorgd dat wanneer je naar onder scrolt de menu balk verdwijnt, maar dat die terug komt het moment dat je weer naar beneden scrolt.

Verder nog ontwerpen uitgetekend voor het responsive maken van de resultaten pagina, en dan is de volgende stap dit ook te gaan coderen.

<img src="https://github.com/user-attachments/assets/6b0b63b3-c6e0-4e18-ae88-f075aec8b3bf" width="800">

Hierboven dus wat ik ga maken wanneer het scherm kleiner word.

In het weekend van week 6 dus aan de slag gegaan met het responsive maken van de resultaten pagina, ook heb ik een favorieten pagina toegevoegd en ook deze responsive gemaakt. Het meeste van de songs, de resultaten dus, gingen wel soepel. Het staat in een grid en met media queries word er gezorgd dat de positie en grid layouts veranderen. Er zijn wel nog teksten die ik meer binnen kaders wil houden, lukt in principe wel met overflow en nowrap en dergelijke, maar de ellipsis wouden niet werken, kan zijn omdat er het grid geen duidelijk afmetingen heeft waar de ellipsis op reageert, maar dat is een dingetje voor laten mocht er tijd over zijn.
Waar wat meer moeite in gestoken is, is de filters links uit het scherm krijgen bij een te smal scherm, en te zorgen dat er een knop kwam die de filters weer terug bracht, vooral het soepel uit beeld brengen en terug brengen was nog wat, uiteindelijk de filters position absolute gegeven en de column met resultaten wat ruimte gegeven links, zo was het prima met transition soepel te krijgen. Ik had wel wat problemen met een achtergrond, of eigenlijk een overlay maken die de achtergrond verduisterde wanneer de filters geopend waren bij een smal scherm. Maar toen gagaan voor een div met een sluitknop erin die gemaakt word wanneer er op de filterknop gedrukt word. Maar helaas lukte dat niet soepel te animeren, omdat de div gecreëerd word op het moment dat de filters het scherm in komen, was er niet echt een beginstand om op te animeren. Na een tijd gespeeld te hebben met verschillende keyframe animaties en transitions heb ik gezorgd dat er een div met een sluitknop werd toegevoegd wanneer het scherm smal genoeg was zodat de filters verdwenen, zo was de achtergrond fade (overlay) er al, een kon die mooi geanimeerd worden.

<img src="https://github.com/user-attachments/assets/a2aca19d-cc12-488c-927b-1f677b0638cc" width="600">

Hier de code die de overlay div met de button toevoegt wanneer het scherm smaller dan 750px word. Op deze manier was uiteindelijk alles netjes responsive, een ook geanimeerd om er een soepel en mooi geheel van te maken.

Competenties die ik hierbij kan halen zijn verbeelden en conceptualiseren, vooral omdat ik nu verder ben gegaan met conceptualiseren van onze verbeeldingen, natuurlijk het verbeteren en gebruik fijner maken door verder in te gaan op wat ik al gecodeerd had. Zo zijn er ook wel prototypen en uitwerken te vinden en oriënteren en begrijpen, het eerste omdat ons idee verder uitgewerkt word tot een werkend en mooi geheel, en het tweede omdat ik ook nog steeds veel opzoek ben nar manieren en methodes om mijn doelen te bereiken.

# Week 7

Dit was zeker een leuke en interessante week, ben ook wat bezig geweest met de backend, waarin ik ook weer nieuwe dingen heb geleerd. Zo was het eerste doel de songs die we uit de database hadden gehaald op de resultaat pagina te tonen, waar we dan kunnen filteren en sorteren. 
Het begon ermee dat ik de JSON met de tracks dus zichtbaar moest krijgen, er was al een gedeeltelijk opzetje gemaakt door Manuel, daar mee verder gegaan.

<img src="https://github.com/user-attachments/assets/10001ff2-7039-4662-b68f-9b957e32bdf8" width="800">

Hier word de ejs filter-sorteer gerenderd met variabele tracks, wat een array van objecten is, in dit geval dus de songs/tracks die uit onze api komen. Vervolgens dus de song.ejs die in filter-sorteer word opgeroepen, wat de template is voor een song, die met een forEach, en <%= %> gebruiken om de juiste data op de juiste plek te zetten, wat te zien is in de volgende afbeelding.

<img src="https://github.com/user-attachments/assets/ebc634d6-ee55-4353-8b98-4c50d3d0d38d" width="800">

Het probleem was dat er op het moment dat ik dit moest doen nog best een hoop data miste, zoals onder andere de album cover, afspeelduur, populariteit en zo voort. Dus toen kreeg ik de uitdaging dit toe te voegen, in eerste instantie was het idee via de frontend, dus per track de id opzoeken en dan de extra data toe te voegen, maar dit ging toch vrij snel de deur uit aangezien dat het laden van de pagina nogal lang zou gaan duren, dus toen bij de code in de server waar de data naar de frontend word gestuurd wat dingen toegevoegd zodat de data werk toegevoegd en opgeslagen van de JSON voor onze tracks. Heb helaas niet de volledige code meer, want het is nu toegevoegd aan de scraper van Manuel, om nu alle data vanaf dezelfde plek tegelijk toe te voegen.

<img src="https://github.com/user-attachments/assets/deeaef6d-1869-491d-a787-b8986e33d0a1" width="800">

De code hierboven is een deel van de code die ik gebruikt had voor het toevoegen van data, dit had ik tijdelijk met een nieuwe route gedaan, in eerste instantie deed ik dat niet, en ook niet met een limit, waardoor alle data tegelijk werd opgeroepen, en dat werd al gauw teveel aanroepen voor de spotify api. Dus toen maar zo. Waar gezocht word naar de tracks zonder die data, dan de data via de api ophaalt en deze koppelt aan de track met de matchende id.

Hier toch best lang mee bezig geweest, ook vooral met de previewUrl die een 30 seconde preview van het liedje moest toevoegen, maar die kwam telkens terug als null, niet aanwezig dus. Dus ik dacht de tracks die we hebben hebben geen preview. Gelukkig bleek het anders te zitten, iets met dat spotify het niet meer ondersteunde, maar dat heeft Manuel opgelost.

Na al de belangrijke data te hebben toegevoegd en de tracks uit de api op de pagina te zien waren heb ik nog paginatie toegevoegd, dit omdat het rond de 500 tracks waren, en het dus een erg lange lijst was geworden.

