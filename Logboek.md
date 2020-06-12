## Maandag 18 mei
Briefing gehad met Joost de Boo, Ramon en Vasilis. We hadden het idee dat we nog een klassikale kick-off zouden hebben. Daarom hadden we met Joost om 13:00 af gesproken. Maar dit bleek een miscommunicatie te zijn. Toen hebben de afspraak gewoon laten staan en hebben wij ons nog even kunnen voorbereiden.

Tijdens de debriefing ging alles vrij vlot. Joost begon te vertellen over het Aria project en de betrokkenen. Een gave uitdagende opdracht voor ons. En mochten we tijd overhouden is het makkelijk om iets te verzinnen waar wij ons op vast kunnen bijten. Omdat het project en wat erbij komt kijken oneindig uitbreidbaar is.

Na het gesprek hebben wij gelijk een debriefing geschreven op basis van de briefing van Joost met een oog naar de opdrachtomschrijving zelf. Wat opvalt, maar niet gek is, is dat de opdrachtomschrijving zoals wij die lazen, een stuk duidelijker werd naarmate het gesprek vorderde. Als je iemand spreekt kun je veel beter achterhalen wat iemand precies bedoelt en verder vragen natuurlijk.

## Dinsdag 19 mei
Vandaag hadden we aan het einde van de dag met Joost afgesproken om de debriefing door te nemen. Zo hadden wij nog even tijd om wat dingen te onderzoeken om te kijken waar mogelijke knelpunten, uitdagingen liggen. Op basis daarvan hebben we de debriefing nog even kort aangepast.

Verder ben ik bezig geweest met het optuigen van de OAUTH flow die doorlopen moet worden om in te kunnen loggen bij Spotify. Dit is nodig om gebruiker specifieke data op te kunnen halen van Spotify. Ik ben begonnen bij een voorbeeld van Spotify zelf waarin zij uitleggen wat er grofweg gebeurt. Daarna hebben we dat getweakt en omgevormd naar wat wij nodig hebben.

Toen hebben we de debriefing doorgesproken met Joost en nog wat vragen gesteld. Het is bij een debriefing belangrijk om ook aan te geven wat we vooral niet doen. Niet om bot over te komen, maar om aan te geven dat wij ons daar niet mee bezig gaan of kunnen houden de aankomende 5 weken. Het is lastig om te bedenken wat we allemaal niet gaan doen. Er zijn zo gigantisch veel dingen zijn die buiten de scope vallen van dit project nu, dat het moeilijk is om te beslissen wat handig voor Joost is om te lezen. Daarom hebben we ervoor gekozen om wat punten op te schrijven die wel met dit project tee

## Woensdag 20 mei
Woensdag ben ik aan de slag gegaan met de
## Donderdag 21 mei

## Vrijdag 22 mei

## Maandag 25 mei
Verder gegaan aan de app, coaching gesprek gehad met Vasilis, die gaf ons de tip om nog een goed blik verf open te trekken voordat we met Joost in gesprek gingen. Dat hebben we gedaan. Echter hebben wij Joost die dag niet gesproken omdat Joost even niet in de buurt was. Dit hebben we de dag daarna opgepakt en toen was hij blij verrast met wat we allemaal al hadden.

## Dinsdag 26 mei

## Woensdag 27 mei
Feedback Code review
Blijf progressive enhancement, accesability in gedachten houden (wat wij wel doen, maar wat een uitdaging begint te worden met een halve SPA). We kunnen experimenteren met Vue.js en Nuxt.js om te kijken of we en isomorphic / univeral app kunnen maken. De voordelen daarvan zijn: performance boost en meer controle want veel elementen / views worden SSR, daardoor ook meer accesability out of the box en meer kans om het zelf meer toegankelijk te maken, en SEO is een bonus omdat pagina's nu ook echt geïndexeerd kunnen worden. Het grootste pluspunt is dat we stijl en interactiviteit en de states daarvan kunnen scopen binnen componenten wat op de lange termijn veel meer overzicht biedt. Hierdoor wordt het meer behapbaar, kunnen we het beter onderhouden en kunnen we er beter op voortborduren.

## Donderdag 28
Feedback Design review
Grouping, kleur, kleurpallet, transparantie, (nabijheid is juist het probleem), dus 



## Vrijdag 12 juni
Vandaag ben ik aan de slag gegaan met het analyseren van kleuren in een afbeelding. Ik had een tijd geleden zelf een klein experiment gedaan waarbij ik de prominente kleur middels een package uit de afbeelding data kon halen.

Dit gebeurde server-side. Want je moet de afbeelding kunnen uitlezen. Tot ik erachter kwam dat het ook eventueel mogelijkheden zijn via de client.

Ik dacht, wanneer is het nodig om de albumcover kleur te weten? Op het moment dat er een huidig gespeeld nummer is en op het moment dat deze wordt geüpdate. Dan zouden we de albumcover kleur kunnen berekenen.

Wanneer en hoe updaten we de data? Middels een interval die eens in de zoveel tijd een call doet naar onze API, die doet een call naar Redis en naar de spotify/now-playing endpoint en de response met hetzelfde nummer met progress of een nieuw nummer wordt teruggestuurd.

Maar als we continu een nieuwe request en een response hebben, willen we niet elke keer ook nog: 
1. Afbeelding request doen en readstream naar writestream
2. Afbeelding uitlezen
3. Analyse
4. Swatches filteren
5. Prominente kleur terug sturen

dit doen we liever alleen op het moment dat het nummer wijzigt.

We hebben overwogen om te kijken of we niet de Redis cache kunnen terug sturen als het nummer nog hetzelfde nummer is, maar dat kan weer problemen veroorzaken bij het ophalen van de status, de progressie in milliseconden etc.

Wat is dan de oplossing? Altijd de nieuwe data terugsturen? 