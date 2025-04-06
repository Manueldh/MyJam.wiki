# Conceptualisatie

## **Brainstorm concept**

Met conceptualiseren zijn we begonnen met verschillende thema's en onderwerpen op tafel gooien die we zelf interessant vinden. Hieruit kwamen: games, films, muziek, boeken, sport en persoonlijkheden. We hadden al snel een overeenstemming bij muziek en zijn hier op door gegaan. We dachten aan verschillende sub-onderwerpen onder muziek waarmee een matching website mogelijk gemaakt kan worden. De verschillende richtingen die zijn overwogen zijn: concerten, recente stream activiteit, het spelen van een muziekinstrument en de LP verzamelaars community. Ook dachten we na over het combineren van muziek en films in 1 app: op basis van een recent bekeken film de soundtrack ontdekken via een app. 

![mindmap](https://github.com/user-attachments/assets/627fa0e1-37b3-442f-be20-1804a09d74d7)

## **Uiteindelijk Idee:**

We zijn uiteindelijk richting de hobby van het bespelen van een muziekinstrument gegaan.

Op basis van de muziekinstrument die je speelt nummers ter inspiratie aangeboden kijken om zelf te kunnen spelen. Hierin kunnen we verschillende kanten op met filteren en sorteren en verschillende soorten detail content aanbieden. 

### _Doelgroep_
Onze doelgroep bestaat uit mensen die een muziekinstrument bespelen, variërend van beginners tot gevorderden. Ze hebben een passie voor muziek en zoeken inspiratie om nieuwe nummers te spelen. Dit kunnen jongeren zijn die net beginnen met gitaar, maar ook volwassenen die een nieuw instrument leren. Onze app helpt hen bij het ontdekken van geschikte nummers, afgestemd op hun speelniveau, muzieksmaak en instrument.

**Onderzoek doelgroep**

Als je kijkt naar bestaande app die door mensen worden gebruikt die een muziek instrument bespelen, dan zijn deze over het algemeen gebruiksvriendelijk en toegankelijk. Ze zijn eenvoudig te navigeren wat efficiëntie bied. Voorbeeld: Yousician. 

Wat heeft Yousician dan?
* Eenvoudige interface en visuele ondersteuning, gebruikers komen hierdoor makkelijk door de stappen. 
* Aanpasbare moeilijkheid
* Breed instrumentbereik: ondersteund verschillende instrumenten wat dus voor een groter publiek toegankelijk is.

Daarnaast bieden veel vergelijkbare apps een breed scala aan liedjes en genres dat gebruikers meer keuzes biedt in het leren van nummers die aansluit bij hun persoonlijke voorkeuren, wat de motivatie kan verhogen. 

Tot slot is een heel belangrijk punt voor mensen die een muziek instrument bespelen, dat er flexibiliteit en aanpasbaarheid in de app toegepast is op gebieden zoals leerdoelen, vaardigheidsniveau en soorten muziekstukken. Dit wordt naar voren gebracht in verschillende reviews en artikelen dat dit een groot pluspunt is, maar ook een soort standaard.

Op basis van vergelijkbare apps kunnen we dus al afleiden wat er nodig is om een goede app voor onze doelgroep neer te zetten.


## **Gebruikersbelangen:**

* **Muziekaanbevelingen:** Gebruikers willen dat de app hen muzieknummers aanbeveelt die passen bij hun speelniveau, muzieksmaak en instrument. Dit helpt hen om nieuwe muziek te ontdekken zonder door een enorme lijst te moeten zoeken.

* **Filteren op moeilijkheidsgraad:** Muzikanten willen gemakkelijk kunnen filteren op moeilijkheidsgraad om ervoor te zorgen dat de muziek die ze willen spelen geschikt is voor hun huidige vaardigheden, of ze nu net beginnen of al gevorderd zijn. 

* **Filteren op instrument:** Gebruikers willen hun muziek aanbevelingen kunnen afstemmen op het instrument dat ze bespelen. Dit zorgt ervoor dat ze alleen nummers te zien krijgen die relevant zijn voor hun specifieke instrument.

* **Filteren op genre:** Muzikanten willen kunnen filteren op muziekgenres, zodat ze nummers kunnen vinden die passen bij hun persoonlijke smaak. Dit maakt de app meer gepersonaliseerd en aantrekkelijker voor gebruikers.

* **Nummers opslaan:** Gebruikers willen nummers kunnen opslaan in hun favorieten, zodat ze deze later gemakkelijk kunnen terugvinden of nog een keer kunnen oefenen.

* **Beveiligd inloggen:** Voor veiligheid en privacy willen gebruikers een beveiligd inlogsysteem. Dit zorgt ervoor dat hun gegevens en voorkeuren goed beschermd zijn.

* **Toegankelijk in responsive:** De app moet toegankelijk zijn op verschillende apparaten, van smartphones tot tablets en laptops, zodat gebruikers de app altijd kunnen gebruiken, waar ze ook zijn.

* **Luisteren van muziek:** Gebruikers willen de mogelijkheid hebben om muziek direct via de app te beluisteren, zodat ze kunnen bepalen of ze het nummer willen spelen, zonder de app te hoeven verlaten.

* **Standaard details muziekstuk:** Gebruikers willen basisinformatie over elk muziekstuk kunnen inzien, zoals de artiest, het jaar van uitgave, en eventueel een korte beschrijving van het nummer, zodat ze meer context hebben bij het kiezen van een nummer.

## **Technische analyse:**

* **Mangodb voor gebruikers:** We gebruiken MongoDB om gebruikersgegevens op te slaan omdat het flexibel is en makkelijk om te schakelen tussen verschillende datatypes. Dit helpt ons om snel gegevens zoals voorkeuren en favoriete nummers op te slaan en te beheren.

* **Spotify API voor de liedjes:** De Spotify API biedt toegang tot miljoenen nummers, waardoor we geen muziek zelf hoeven te hosten. Gebruikers kunnen muziek direct via de app beluisteren, en we kunnen gepersonaliseerde aanbevelingen doen op basis van hun voorkeuren.

* **Gebruik van EJS voor de templates:** EJS wordt gebruikt om dynamische HTML-pagina’s te genereren. Dit zorgt ervoor dat we gegevens zoals muziekaanbevelingen en gebruikersinformatie makkelijk kunnen tonen zonder de pagina te vernieuwen.

* **Express voor de server:** Express wordt gebruikt om de server te beheren. Het maakt het eenvoudig om routes en verzoeken van de gebruiker te verwerken en zorgt voor snelle communicatie tussen de frontend en backend.

* **Node.js voor algemene backend:** We kiezen voor Node.js voor de backend omdat het snel en efficiënt is in het verwerken van meerdere gelijktijdige verzoeken, wat zorgt voor een soepele gebruikerservaring in de app.

### _Componenten_
* Account maken
* Muziekinstrument kiezen
* Zoeken
* Filteren & Sorteren
* Audio's beluisteren
* Opslaan in favorieten

### _Look & Feel_

Een speelse & dynamische app met leuke kleurtjes die creativiteit stimuleert.

![moodboard](https://github.com/user-attachments/assets/324fde08-eac7-458b-a47d-daa697ca20cd)


## Job stories

Zoekfunctionaliteit
* Wanneer de gebruiker een nieuw nummer wilt vinden om te spelen, wil hij gebruik maken van de zoekfunctie zodat hij kan filteren en sorteren op genre, instrument en moeilijkheidsgraad. 

Persoonlijke voorkeuren
* Wanneer de gebruiker voornamelijk een specifieke genre speelt, wil hij/zij dat de app zijn voorkeur onthoudt en vooral nummers uit dat genre aanbeveelt.

Inspiratie
* Wanneer de gebruiker geen idee heeft welk nummer hij/zij wilt bespelen, wilt hij dat de app een willekeurig nummer aanbeveelt op basis van voorkeuren, zodat hij snel en makkelijk nieuwe muziek ontdekt.

Navigatie
* Wanneer de gebruiker een lijst met aanbevolen nummers bekijkt, wil hij direct een preview kunnen horen, zodat hij sneller kan beslissen of het een interessant nummer is.

Personalisatie
* Wanneer de gebruiker door zoekresultaten bladert, wil hij een favorieten lijst kunnen maken, zodat hij nummers kan opslaan en gemakkelijk terug kan vinden.

Ontdekking
* Wanneer de gebruiker in een andere stemming is dan normaal, wil hij dat de app af en toe iets onverwachts aanbeveelt, zodat hij uit zijn comfort zone kan stappen binnen de muziek.

Sociale functie
* Wanneer de gebruiker een nummer geweldig vind wilt hij deze kunnen delen met zijn vrienden, zodat zij het ook kunnen proberen.

Community
* Wanneer een bepaald nummer vaak wordt gespeeld door andere gebruikers van hetzelfde niveau, dan wil de gebruiker deze kunnen zien, zodat het duidelijk is welke nummers populair zijn binnen een bepaalde groep.

Beoordeling
* Wanneer de gebruiker een nummer moeilijk vind, wil hij in de app kunnen zien hoe anderen het beoordelen qua moeilijkheidsgraad, zodat hij beter kan inschatten of het geschikt is.

Integratie met andere platforms
* Wanneer de gebruiker een nummer zoekt, wil hij de direct bijhorende Youtube-tutorials kunnen vinden, zodat hij sneller de oefening kan oppakkken.

Info nummer
* Wanneer de gebruiker een lijst met nummers bekijkt, wil hij direct kunnen zien of er een backing track beschikbaar is, zodat hij makkelijker mee kan spelen.

Geschiedenis
* Wanneer de gebruiker een nummer eerder heeft gespeeld, wil hij dit kunnen markeren als 'gespeeld' in zijn profiel, zodat hij bijhoud wat hij al heeft geprobeerd.

Aparte lijst
* Wanneer de gebruiker een nummer te moeilijk vind, wil hij deze kunnen opslaan in een map 'toekomstige uitdaging', zodat hij deze later terug kan vinden.

Nieuw instrument
* Wanneer de gebruiker een nieuw instrument leert spelen, wil hij dat de app aanbevelingen daarop aanpast, zodat hij nummers krijgt die geschikt zijn voor beginners.

Zoeken op artiest
* Wanneer de gebruiker een artiest opzoekt via de zoekmachine, wil hij dat hij niet alleen nummers van die artiest maar ook soort gelijke content, zodat hij meer inspiratie kan vinden.

Soort muziekstuk
* Wanneer de gebruiker solo's wilt spelen, wil hij hierin kunnen filteren, zodat hij de specifieke content krijgt die hij zoekt.

Informatie nummer
* Wanneer de gebruiker een nummer heeft gevonden, wilt hij andere informatie kunnen lezen over de origin van het nummer, zodat hij zijn muziek kennis kan verbreden.

Willekeurige knop
* Wanneer de gebruiker nieuwe muziek wilt ontdekken, wil hij een verrassing's knop die willekeurige muziek aanbiedt, zodat hij meer kan ontdekken.

Favoriete artiest
* Wanneer de gebruiker een favorieten artiest heeft, wilt hij deze kunnen opslaan op zijn profiel, zodat hij snel en gemakkelijk bij muziek van die artiest kan komen.

Tijdperiode filteren
* Wanneer de gebruiker muziek binnen een bepaalde periode wilt bespelen, wil hij hierop kunnen filteren, zodat hij bijvoorbeeld muziek uit de jaren 80 kan uitkammen.

## Lo-fi wireflow

<img width="990" alt="wireflow" src="https://github.com/user-attachments/assets/d3772f31-0ce6-4e63-9bc8-9f6c0a6cfc48" />

## Hi-fi ontwerpen

<img width="990" alt="Scherm­afbeelding 2025-03-07 om 14 48 01" src="https://github.com/user-attachments/assets/ccebfb72-7281-43b4-a912-24a5598cfe32" />

## Competenties
In de eerste week waarin we zijn gaan samen werken hebben we al een proces doorstaan dat kan gekoppeld worden aan verschillende competenties. Zoals: oriënteren en begrijpen, verbeelden en conceptualiseren, prototypen en uitwerken.

### Oriënteren en begrijpen
We hebben producteisen onderzocht waarin we ons op willen focussen in onze webapp en vervolgens hebben we onderzoek gedaan naar wat mogelijk is qua technische eisen. Hierbij hebben we het over databases, API'S en voor de toepassende code benodigdheden (Node.js en express etc.). Maar ook hebben we visueel onderzoek gedaan aan de hand van moodboards en wireframes om verschillende mogelijkheden van onze toekomstige web-app op tafel te leggen. 

We dachten eraan naar nader onderzoek om de Spotify API te gebruiken voor de muziek data. Alleen heeft deze database niet alle elementen waarop we willen kunnen filteren en sorteren (zoals instrumenten en moeilijkheidsgraad). We zijn nog in onderzoek of we hierin chatgpt deze data misschien kan aanvullen.

### Verbeelden en conceptualiseren
Om ons idee tot leven te wekken hebben we in eerste instantie mindmaps gemaakt om onze mogelijkheden te bekijken qua concept. We willen graag voor een concept gaan dat ieder teamlid in geïnteresseerd is. We zijn zo gekomen bij een app voor mensen die een muziek instrument bespelen en inspiratie zoeken voor liedjes. Om dit idee verder te verbeelden en conceptualiseren zijn we aan de slag gegaan met een visueel moodboard en een lo-fi ontwerp. Vervolgens zijn we samen in gesprek gegaan over welke look en feel wij allemaal individueel hebben bij het thema van onze webapp. Hieruit kwamen kleuren zoals geel en oranje naar voren en waren we het hier snel over eens.

We hebben een nieuwe visuele moodboard gemaakt op de afgesproken look en feel en vervolgens zijn we van lo-fi naar hi-fi gaan ontwerpen met de gekozen stijl.

<img width="400" alt="Scherm­afbeelding 2025-03-09 om 18 22 25" src="https://github.com/user-attachments/assets/bf666d96-4686-41a1-b0a3-ab2243cd36a7" />

### Stijlblad
<img width="400" alt="Scherm­afbeelding 2025-03-09 om 18 23 07" src="https://github.com/user-attachments/assets/48548486-d613-46c0-8be5-8a6fa86c0aed" />

### Logo iteraties
<img width="400" alt="Scherm­afbeelding 2025-03-09 om 18 25 29" src="https://github.com/user-attachments/assets/2e2df70d-00f0-4112-936c-c82e6aa5d27e" />

# Proces

In week 2 zijn we allemaal vooral aan de slag gegaan met coderen. We hebben ons gefocust op het neerzetten van een inlog pagina en een registratie pagina. Hierin zijn we ook vooral gaan stoeien met mergen en branches. We merkten dat we hierin toch nog wel een beetje problemen of verwarringen in ervaarden. Een punt die we nog goed moeten bespreken met elkaar. De front-enders zijn aan de slag gegaan met CSS en HTML in ejs templates. De back-enders zijn aan de slag gegaan met kunnen inloggen in het formulier met je eigen account (en dat je niet al een bestaande gebruikersnaam kan registreren), en er is grondig onderzoek gedaan naar de Spotify API en andere muziek databases die wij willen gebruiken (eventueel als dit lukt).

## Plannen voor week 3
* Design website met flow afronden zodat de front-enders zonder onduidelijkheden kunnen gaan coderen.
* Muziek database toevoegen
* Bespreken gebruik ListJS
* Duidelijkheid over branches en mergen. (Voorstel: misschien toch branch per teamlid ipv. per functie).


## Redesign
Deze week was er een moment waarin we onze site lieten zien aan andere mensen buiten ons team. Toen kregen we vaker de opmerking dat de combinatie van oranje en wit heel zakelijk overkomt maar niet echt de sfeer van ons concept goed overbrengt. De speelse en dynamische sfeer die we willen neerzetten komt niet echt over. We kwamen er vervolgens achter dat grotendeels het team eigenlijk zelf ook van mening was dat de oranje met wit niet helemaal passend was. We zijn hierin nog verder gaan ontwerpen en kleuren gaan opzoeken in blauw en paars.

<img width="600" alt="Scherm­afbeelding 2025-03-14 om 19 10 34" src="https://github.com/user-attachments/assets/990be2e1-4c97-4392-8520-9a5ec3e88fa1" />

Niet iedereen was het eens met de kleur blauw/paars dus zijn we vervolgens nog even door gaan brainstormen op oranje. We hebben uiteindelijk gekozen voor een meer dark-mode uitstraling om het minder zakelijk en formeel te laten lijken. Hiermee ze we toch meer tevreden met de uitstraling en konden de front-enders aan de slag met dit aanpassen in de CSS.

<img width="1500" alt="Scherm­afbeelding 2025-03-14 om 19 16 07" src="https://github.com/user-attachments/assets/55f0de8b-640f-4389-b64e-3e68143ccca5" />

**Paar close-ups:**

<img width="400" alt="Scherm­afbeelding 2025-03-14 om 19 19 06" src="https://github.com/user-attachments/assets/4324d8c8-568b-435c-ad49-d135c8960bcd" />

<img width="400" alt="Scherm­afbeelding 2025-03-14 om 19 20 44" src="https://github.com/user-attachments/assets/59da3b5a-e4eb-478b-8fa7-2e1bb9d596b1" />

<img width="400" alt="Scherm­afbeelding 2025-03-14 om 19 19 40" src="https://github.com/user-attachments/assets/7c773b0f-b3b7-43e4-92cf-08df84918eab" />

## Front-end vs Back-end

Binnen het team zijn we nog in gesprek over de aanpak voor het verwerken van requests naar de Spotify API en de database. We overwegen of deze eerst via de server (backend) moeten verlopen of direct vanuit de frontend uitgevoerd kunnen worden. Het is wel een functie wat er aan zit te komen aangezien andere taken zoals CSS en databases, accounts maken etc. al bijna afgerond zijn. 

## Evaluatie

Gedurende het project hebben we meerdere keren feedback verzameld van mensen buiten ons team om ons prototype te evalueren. Rond week 4/5 ontvingen we tijdens een peer review van een ander team de opmerking dat onze kleuren niet goed aansloten bij het muzikale thema van ons concept. Op basis van die input besloten we onze visuele stijl aan te passen. We experimenteerden met andere kleuren en introduceerden een dark mode, die we opnieuw voorlegden aan dezelfde groep. Zij vonden dit visueel sterker en beter passen bij het onderwerp.

In de laatste week hebben we gebruikerstests gedaan met familieleden. Zo heeft Manuel zijn zusje, een beginnende gitarist, de site laten testen. Zij vond de site duidelijk, eenvoudig te gebruiken en vond het een leuke toevoeging dat je direct een preview van een liedje kon horen. Wel miste ze de mogelijkheid om de nummers ook echt te oefenen, bijvoorbeeld via bladmuziek of oefenopties. Dat hebben we vanwege de beperkte tijd niet kunnen maken, maar het liet wel zien waar we het product in de toekomst kunnen uitbreiden.

Marieke heeft het prototype getest bij haar ouders. Zij vonden het product indrukwekkend, maar stelden soortgelijke vragen over of je de nummers ook kon bespelen of bladmuziek kon inzien. Daarnaast merkten ze op dat ze wat meer visuele elementen misten, zoals afbeeldingen. Vanuit het team hadden wij bewust gekozen voor een minimalistische stijl om de site toegankelijk en overzichtelijk te houden, maar het was waardevol om dit soort voorkeuren mee te krijgen vanuit een ander perspectief.

De verschillende evaluatiemomenten leverden ons waardevolle inzichten op. Sommige feedback hebben we direct toegepast, zoals de visuele aanpassing met betrekking tot kleurgebruik, terwijl andere suggesties (zoals bladmuziek en meer afbeeldingen) door tijdsdruk of keuzes in onze focus niet zijn meegenomen.






 