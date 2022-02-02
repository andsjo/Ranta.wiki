# Design och utveckling  
Här beskrivs kod och kodmoduler, förslag på ansvarsområden för utvecklare, utvecklingsramverk och organisation, implementationsstruktur och driftsanvisningar för produkten. En mer noggrann beskrivning finns i ett Design-dokumentet, i en Utvecklingsplan och i ett Implementations- och driftdokument.  
## Utveckling av kod
- koden utvecklas i C med ramverket [http://www.mingw.org/](http://www.mingw.org/)
- koden kommenteras enligt följande ..
- namngivning av variabler, konstanter, funktioner mm enlig ..
- filer och filnamn namnges enligt följande  ..  
- test av kod och system enligt följande, [se Test](https://gitr.sys.kth.se/as/Ranta/wiki/Test)
- commit och push varje dag (innan hemgång), merge till master på fredagar efter gemensamt beslut i projektgruppen.
- utvecklingsordning av kod och "release"-plan

### Ansvarsområden för utvecklare
Innan design av källkoden börjar så är det bra att fundera på hur ansvars- och arbetsfördelning mellan de olika utvecklarna kan se ut. Önskan är att ha separerade kod-moduler (liten koppling mellan moduler och hög inkapsling) som kan utvecklas och testas var för sig.

Ansvarsfördelning skall/bör utnyttja strukturen i den valda Arkitekturen men också **passa för en kommande design av koden**.

![Ansvarsfördelning 1](https://gits-15.sys.kth.se/as/RantaPaRanta/blob/master/Wiki-files/Ansvar1.png)

![Ansvarsfördelning 2](https://gits-15.sys.kth.se/as/RantaPaRanta/blob/master/Wiki-files/Ansvar2.png)

### Fil-beroenden  
Filer (och paket) för kod är i analogi med arkitekturen (ger spårbarhet)

![Ansvarsfördelning 2](https://gits-15.sys.kth.se/as/RantaPaRanta/blob/master/Wiki-files/Design-filer.png) 

### Filkataloger för kod  

![Ansvarsfördelning 2](https://gits-15.sys.kth.se/as/RantaPaRanta/blob/master/Wiki-files/Kataloger-filer.png)

## Implementation i driftsmiljö

## "Release"-plan
**Release date** = _"Date when a product, press release or news story will be released to the public. The release date is announced in advance to provide consumers and other interested parties specific details regarding the release. This may include the date, day, hour or even minute of the upcoming release"._

Read more: http://www.businessdictionary.com/definition/release-date.html

## Driftsanvisningar

## Systemdokumentation