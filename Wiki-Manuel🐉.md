# 1️⃣ Oriënteren en begrijpen
## Gebruikersbelangen
In week 3 (eerste week van groepsproject) zijn we aan de slag gegaan met ons project, en zijn we gaan starten met het verzinnen van een idee. We hebben hiervoor een mindmap gemaakt met verschillende soorten hobby's en hebben vanuit hier gekozen voor muziek, en vanuit daar zijn we op ons idee gekomen. Bij ons idee hebben we vervolgens de doelgroep gekozen en onderzocht, hierbij hebben we ook al naar andere apps gekeken om te kijken wat bij onze doelgroep past. Ook hebben we vanuit deze doelgroep al een lijst van gebruikersbelangen bij ons idee gemaakt. Dit hebben we vooral als team gedaan en zo heeft iedereen zijn eigen input gegeven en hebben we hierbij 1 mooie lijst gemaakt.

## Technische Analyse
We hebben ook een technische analyse gemaakt waarin we hebben gekeken naar welke packages we gingen gebruiken en welke api's en eventuele databases. We hebben eerst componenten bedacht bij onze app zodat we vanuit hier kunnen kijken naar wat voor packages en api's we nodig hebben zo bedachten we voor de muziek en het muziek afspelen de Spotify api. Maar we hebben eigenlijk het gehele project packages toegevoegd, zo wilden we in week 8 de covers van de nummers op onze app tonen alleen bleek dat dit niet meer werkte met de normale Spotify api. Toen heb ik opgezocht hoe ik dit wel kon doen en kwam ik via Reddit op: https://www.npmjs.com/package/spotify-preview-finder uit. Deze package kon ik toevoegen aan mijn Spotify scraper en zo konden we toch de linkjes van de covers in onze database krijgen. 

# 2️⃣ Conceptualiseren & Verbeelden
## Conceptontwikkeling
We hebben verschillende brainstormsessies gehad om ons concept en de dingen daaromheen te bedenken. Bij de mindmap hebben we allemaal onze eigen ideeën opgeschreven, persoonlijk kwam ik met muziek en had ik hier eigenlijk ook al gelijk ons idee bij. Zelf leer ik ook een instrument en kom hierbij veel frustraties tegen dus het leek mij leuk om hier iets mee te doen. Samen met het gehele team hebben we hierbij een concreet concept bedacht en ook allemaal een paar job stories. 

## Visueel communiceren
Bij ons concept was er al bedacht dat we de kleur oranje gingen gebruiken dus heb ik hier een aantal verschillende concepten bij gemaakt voor de login pagina zodat we een stijl konden vastzetten en de rest van ons concept kunnen ontwerpen. 
![image](https://github.com/user-attachments/assets/a9ecbd2f-cec6-4efd-88bf-b1b016310877)
Na het maken van deze hebben we een stijl besloten en heb ik nog een aantal andere pagina's ontworpen. 
![image](https://github.com/user-attachments/assets/39d500a1-36f8-48d1-8433-547afbd3141b)

Na een tijdje kwamen we er wel achter dat we de kleuren eigenlijk toch niet goed genoeg vonden en dat we vooral een darkmode wilden. Toen heb ik alle schermen opnieuw ontworpen voor een darkmode. Als allereerst zijn we ook nog gaan kijken naar een andere kleur alleen wilden we na overleg toch bij oranje blijven.
![image](https://github.com/user-attachments/assets/f0c49a21-d6b1-4a0d-9347-520302077977)
![image](https://github.com/user-attachments/assets/0f3c0a17-0765-471d-98b4-4750856ce3dc)

## Stijlgids
Bij het ontwerpen van de pagina's ben ik bezig geweest met de typografie, kleuren, etc. En Marieke heeft deze uiteindelijk in een stijlblad gezet.

# 3️⃣ Prototypen
## Prototypeontwikkeling


## Documentatie
Voor de Spotify scraper heb ik een readme gemaakt over hoe de scraper voor iemand anders te gebruiken is. Ook heb ik ervoor gezorgd dat alle specificaties duidelijk zijn maar dat er ook aanbevelingen zijn hoe iemand met wat meer code ervaringen het nog kan optimaliseren en nog ideeën voor toekomstige versies.
![image](https://github.com/user-attachments/assets/cc8ed253-d6e1-4c58-a5e7-c09299602a6d)
![image](https://github.com/user-attachments/assets/442adebd-ee46-4b76-b9e9-22b64dd657d8)
De volledige readme is te vinden op: https://github.com/Manueldh/spotify-scraper


# 4️⃣ Evalueren
## Productfeedback


# 5️⃣ Samen ontwerpen
## Feedback op teamrol && Hulp vragen
De eerste 2/3 weken had eigenlijk iedereen wel nog problemen met Github en het mergen en ook ik, we hebben hier toen vaak samen mee gezeten en vaak feedback aan elkaar gevraagd hoe we dit moesten doen. Toen ik voor de eerste keer ging mergen heb ik ook aan Luka gevraagd of we even in een online meeting konden bellen zodat hij kon meekijken aangezien hij het al eerder had gedaan. We kwamen hier ook achter een terugkerend 'probleem'. Github gaf namelijk wel vaker aan dat er conflicten waren op plekken waar er eigenlijk niets aan de hand was.
![Screenshot 2025-03-11 at 13 15 45](https://github.com/user-attachments/assets/858493bb-2778-4131-8fb3-31bf5f4ff054)
Doordat we dit samen deden kwamen we er sneller achter en konden we dit ook delen met ons team.
Zo hebben we eigenlijk allemaal het gehele project feedback aan elkaar gevraagd en persoonlijk heb ik zelf veel gespard met Luka, Luka deed ook de backend dus we konden hierbij elkaar regelmatig helpen. 

Uiteraard heb ik in de les en tijdens feedback sessies ook hulp gevraagd aan de docenten, persoonlijk probeer ik altijd zelf het eerst op te lossen voordat ik echt de hulp ga vragen maar als het echt niet lukte of het duurde te lang vroeg ik hulp aan docenten. Zo had ik best veel moeite met het maken van de favorieten functie en na een feedback gesprek kwam ik eigenlijk tot de realisatie dat het favorieten opslaan anders moest, Sonja zei dat ik de button beter in een form kon zetten en dan een post request kon maken zodat ik dit niet moeilijk hoef te doen met een eigen fetch request via javascript. Ik heb dit gedaan en toen werkte het eigenlijk vrijwel gelijk met een stuk minder code. Wel had ik nog een probleem dat na de actie van het opslaan de pagina maar bleef laden en het uiteindelijk een foutmelding gaf en met hulp van CoPilot kwam ik erachter dat dat kwam omdat ik geen response terugstuur. 
![image](https://github.com/user-attachments/assets/c75b747b-a961-457f-b470-368a7751ed80)
Na wat hulp van Ivo in de les heb ik een redirect toegevoegd wat er voor zorgt dat de pagina dan opnieuw laad. Dit is wel de minder complexe versie omdat het herladen van de pagina wat minder 'professioneel' is dan dat het gewoon soepeltjes gaat en niet herlaad.


# 6️⃣ Georganiseerd ontwerpen
## Projectplanning
We hebben Github issues gebruikt voor de projectplanning.
![image](https://github.com/user-attachments/assets/0b6b5305-b0e6-40f6-a17c-421d15c2d82d)
Achteraf gezien heb ik hier minder gebruik van gemaakt dan dat ik wilde maar dit kwam omdat eigenlijk het al heel soepel liep zonder het altijd in Github te zetten en we wisten allemaal van elkaar waar we mee bezig waren. Op het begin hadden we een aantal doelen wat we wilden met onze app en we hebben eigenlijk gewoon stapsgewijs de doelen verdeeld per persoon en dan deze doelen afgerond. En op een gegeven moment rond week 7/8 hebben we extra functies kunnen toevoegen omdat we tijd over hadden. Zo heeft Luka bijvoorbeeld er voor gezorgd dat er een vrienden functie is op onze app. 

## Verslaglegging
Ik heb wekelijks bijgehouden wat ik heb gedaan en wat de struggles waren, ook heb ik nog teruggeblikt op het project tijdens het schrijven van hoe ik aan deze competenties heb gewerkt.

# 7️⃣ Professioneel ontwerpen
## Zelfreflectie


## Presenteren


# 8️⃣ Vakkundig ontwerpen
## Standaarden



# Week 3
In deze week zijn we gestart met ons project en hebben we ons idee bedacht. We hebben hiervoor een mindmap gemaakt met verschillende soorten hobby's en hebben vanuit hier gekozen voor muziek, en vanuit daar zijn we op ons idee gekomen. Bij ons idee hebben we vervolgens de doelgroep gekozen, hier moeten we wel nog wat meer onderzoek naar doen aangezien we nu alleen de doelgroep hebben gekozen maar nog niet uitgebreid onderzocht. We hebben wel vanuit deze doelgroep al een lijst van gebruikersbelangen bij ons idee gemaakt en ook veel verschillende job stories uitgewerkt, van deze job stories hebben we er 1 uitgekozen die we echt gaan prototypen. 
Na de job stories zijn we aan ons ontwerp begonnen, we zijn allemaal eerst voor onszelf begonnen om te kijken wat voor verschillende ideeën er zijn, en vanuit daar hebben we de beste dingetjes gepakt van de ontwerpen en die samengebracht tot eentje. Toen hebben we de pagina's verdeeld en zijn we allemaal individueel gaan ontwerpen en heeft Marieke hier vervolgens een stijlblad bij gemaakt.

We hebben ook een technische analyse gemaakt waarin we hebben gekeken naar welke packages we gingen gebruiken en welke api's en eventuele databases.
Hierna zijn ik en Luka begonnen met het project starten en op Github plaatsen. Hierbij hebben we al een aantal basis dingen gedaan en hebben we ook alvast wat simpele error handlings toegevoegd, deze willen we wel nog uitbreiden qua vormgeving maar dit doen we later. We hebben ook al een paar routes getest om te kijken of alles werkte. 

Als laatste hebben we ook afspraken gemaakt in ons team, zo hebben we een aantal code regels en hebben we afgesproken om issues te maken in Github als projectplanning.


# Week 4
In week 4 ben ik zelf vooral bezig geweest met de api van Spotify laten werken. Ik liep hier tegen veel problemen aan omdat er nergens echt duidelijk stond hoe het nou moest en ik kreeg verschillende errors. Ik had vooral grote problemen met een temporary authentication key maar op het moment dat ik het schrijf werkt het nu wel, alleen nog niet op de manier die we willen. Op het moment moet de gebruiker zelf met Spotify inloggen om data te kunnen zien, maar we willen dat de gebruiker gewoon kan 'browsen' door muziek zonder zelf een Spotify account te moeten hebben. 
<img width="1177" alt="image" src="https://github.com/user-attachments/assets/cd8ce906-0cf1-48c4-bd67-bf81dbf1dc6d" />


# Week 5
Ik begon in week 5 met de Spotify Api op de juiste manier laten werken, dit vergde eerst wat meer onderzoek naar de Spotify Api zelf en toen kwam ik erachter dat je 2 verschillende flows had om data op te vragen. Een was de Authorization Code Flow en hierbij moet je dus een gebruiker laten inloggen met zijn/haar Spotify account.
<img width="1439" alt="image" src="https://github.com/user-attachments/assets/83890e36-93f1-4bd3-94b2-03c95e1068ae" />
Dit was de manier hoe ik het eerst had gedaan en nu kwam ik er dus achter dat dat de verkeerde was.

Dit is de Client Credential Flow en deze flow hadden wij nodig voor onze website. Hierbij hoeven gebruikers dus niet in te loggen en kunnen we gewoon allemaal muziek data van Spotify opvragen.
<img width="1412" alt="Client Credential Flow" src="https://github.com/user-attachments/assets/7c313d40-5b07-4abe-a326-c0760f42a0e9" />
Wel had ik eigenlijk niet genoeg info aan wat er in de documentation van Spotify stond, ik vond dit allemaal nogal vaag en dit ging er voor mijn gevoel van uit dat je al veel vaker met API's had gewerkt. Wel hebben ze een voorbeeld repo online staan met de code voor een standaard Nodejs project wat ik dus perfect kon gebruiken.
<img width="1417" alt="image" src="https://github.com/user-attachments/assets/f355ee6b-cb27-4cc8-970f-4beee24f65fb" />
Wel werkte dit niet gelijk helemaal dus met wat hulp van Copilot is dat van mij net wat anders geworden en werkt dat perfect.
<img width="542" alt="image" src="https://github.com/user-attachments/assets/14a239ec-99cd-4518-882c-f6e8e3487405" />
Nu kunnen we op onze site info van een liedje in JSON formaat aanvragen als we /track/:id gebruiken in onze url.

Daarna ben ik bezig geweest met een Spotify scraper, dit hebben we nodig om onze database te vullen met muziek vanuit Spotify en daarbij dan onze eigen gegevens toe te voegen. We wilden graag toevoegen welke instrumenten er in het nummer zaten en hoe moeilijk deze waren. We hebben lang gezocht naar een database / api maar konden hiervoor niks vinden dus hebben we besloten om dit random te laten genereren. Ik heb hiervoor een apart project gemaakt waarvan dit de repo is: https://github.com/Manueldh/spotify-scraper
Hierbij had ik weer dezelfde code voor de Spotify Api gebruikt als bij het MyJam project en heb ik deze uitgebreid zodat het 50 liedjes uit een zelf opgegeven genre kan opvragen. Ook dit was niet makkelijk met de documentation van Spotify aangezien zij alles uitleggen met cURL en ik weet niet hoe ik vertaal naar Nodejs.
<img width="584" alt="image" src="https://github.com/user-attachments/assets/f369f76f-9729-41a0-afc8-da77bae5952d" />
Met wat hulp van het internet en CoPilot was het uiteindelijk best te doen aangezien je gewoon aan de Spotify Api kan vragen om tracks op te zoeken in een bepaalde genre. Het was niet mogelijk om 50 random nummers op te zoeken dus kwam ik een forum tegen die als tip gaf om 50 nummers in een bepaalde genre op te zoeken. 
`const data = await spotifyApi.searchTracks(`genre:${genre}`, { limit: 50, offset: offset });`
Nu kon ik handmatig de genre veranderen nadat ik het script had gerund om 50 verschillende nummers op te slaan. Nu was het nog een kwestie van dit opslaan in een database collection en ook ervoor zorgen dat er geen duplicates in konden komen. Met MongoDB is dit best makkelijk aangezien je makkelijk door de database kan zoeken naar id's en als die dan overeenkomen weet je dat je een duplicate hebt.

Het toevoegen van random instrumenten met daarbij ook nog een random moeilijkheidsgraad was ook niet al te lastig, ik had een array met al onze beschikbare instrumenten gemaakt en een functie geschreven die hier 4 random instrumenten uithaalde, en daarvan een object maakte die een random getal van 1 t/m 5 had die de moeilijkheidsgraad van het instrument aangaf. 


# Week 6
In week 6 ben ik begonnen met het opslaan van favorieten, ik merk dat we allemaal nog een beetje confused zijn over wanneer we nou backend en frontend moeten gebruiken of wanneer wat het handigst is. Vandaar dat ik voor deze keer een klein stukje frontend heb geschreven zodat de frontenders door konden gaan met waar ze mee bezig waren. Door dit te doen heb ik al gelijk een beter beeld wat de frontend moet doen als we dit soort functies willen maken dus kan ik ze daar in de toekomst bij helpen. 
Ik kom op het moment wel tegen allemaal verschillende problemen aan. Ik heb nu een div gemaakt die een data-tag genaamd spotify-id heeft en daarin staat het Spotify ID (in de toekomst wordt dit dan dynamisch met de Spotify Api). In die div zit een knop en die moet er voor zorgen dat het opslaat in de favorieten.
<img width="1061" alt="image" src="https://github.com/user-attachments/assets/d1e02511-e7f8-4239-81a7-524f902cef95" />
Dan heb ik gekeken of de gebruiker is ingelogd met Javascript en Express Sessions en als de gebruiker is ingelogd dan wordt er een POST Request gemaakt naar de backend voor de functie om iets op te slaan in de favorieten.

Op het moment lukt dat allemaal en kan de gebruiker ook iets toevoegen als ze ingelogd zijn, alleen op het moment voegt het nog iets undefineds toe ipv de spotify-id. 
<img width="588" alt="image" src="https://github.com/user-attachments/assets/0269194a-425e-491b-bd7f-40d24e209532" />
Ik weet nog niet hoezo dit gebeurd dus dit ben ik op het moment aan het uitzoeken.

Ook crasht de server bij mij op het moment dat ik wil inloggen met een account en ik heb geen idee hoezo dit gebeurd.
<img width="810" alt="image" src="https://github.com/user-attachments/assets/ce84d518-43ed-42a8-988c-b33e2fac12a8" />
Eigenlijk wil ik mergen maar dan niet in de main maar in mijn branch alleen weet ik niet hoe dit moet dus dit zal ik bij het feedback gesprek vragen. 

En als laatste heb ik nog het probleem dat als ik een 2e favoriet wil opslaan dat ik dan een foutmelding krijg. Ik denk zelf dat dit te maken heeft met dat er op het moment iets undefined wordt toegevoegd aan de array en dit niet 2 keer kan dus ik wil dat als eerst oplossen.


# Week 7

Na het feedbackgesprek kwam ik eigenlijk tot de realisatie dat het favorieten opslaan anders moet, Sonja zei dat ik de button beter in een form kon zetten en dan een post request kon maken zodat ik dit niet moeilijk hoef te doen met een eigen fetch request via javascript. Ik heb dit gedaan en toen werkte het eigenlijk vrijwel gelijk met een stuk minder code. Wel had ik nog een probleem dat na de actie van het opslaan de pagina maar bleef laden en het uiteindelijk een foutmelding gaf en met hulp van CoPilot kwam ik erachter dat dat kwam omdat ik geen response terugstuur. 
![image](https://github.com/user-attachments/assets/c75b747b-a961-457f-b470-368a7751ed80)

Na wat hulp van Ivo heb ik een redirect toegevoegd wat er voor zorgt dat de pagina dan opnieuw laad. Dit is wel de minder complexe versie omdat het herladen van de pagina wat minder 'professioneel' is dan dat het gewoon soepeltjes gaat en niet herlaad.

# Week 8
Getest met backend filteren. Favorieten verwijderen, spotify scraper updaten, nummers afspelen.

# Week 9 
Afronden (favorites popup), wiki. 


