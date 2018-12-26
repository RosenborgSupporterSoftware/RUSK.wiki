# Hvordan bidra til RUSK

RUSK sikter på å bestå av nyttige tillegg og fikser for RBKweb-forumet. Vi som står bak kan helt sikkert være kreative og komme på litt av hvert, men sjansen er stor for at det finnes ideer som vi ikke har vært i nærheten av å tenke på. Da tar vi gjerne imot bidrag! Dette kan komme på mange nivåer.

## Jeg har et forslag, og kan programmere

Fantastisk! Målet vårt er å få til litt mer detaljerte beskrivelser av hvordan RUSK-prosjektet er bygget opp, men det burde være mulig å sette seg inn i ved å studere eksisterende prosjektstruktur. De viktigste detaljene du trenger å vite vil typisk være:

- Vi utvikler i Typescript for å få litt drahjelp fra compileren til å sikre korrekt kode.
- Det er foreløpig null automatisert testing som foregår. Hjelp med dette er svært kjærkomment.
- RUSK er bygget opp rundt såkalte `ExtensionModule`-objekter. Dette er isolerte "siloer" med funksjonalitet.
- For hver side en bruker besøker på RBKweb, kjører relevante `ExtensionModule`-objekter.
- Hver `ExtensionModule` er ansvarlig for å angi strukturen på sin konfigurasjon, som RUSK håndterer for deg.
- Vi har en egen simpel mekanisme for logging, og tanken er å bruke denne til alt slik at vi kan samle disse dataene i et eget konsoll.

Når du er ny i prosjektet foretrekker vi at du sender inn en pull request her på github med dine endringer. Etterhvert som du viser at du er seriøs vil du få rettigheter til å bidra direkte.

## Jeg har et forslag, men kan ikke programmere

Vi tar selvfølgelig gjerne imot rene forslag - da er det beste om du kan legge det inn som et ["issue"](https://github.com/RosenborgSupporterSoftware/RUSK/issues) her på Github, men du må gjerne også møte opp og foreslå det på [Gitter](https://gitter.im/RosenborgSupporterSoftware/RUSK) hvor vi av og til henger og diskuterer videre utvikling.

## Kan jeg som ikke-programmerer bidra på noen annen måte?

Ja! Et evig problem med åpen kildekode er å sette av tid til å skrive dokumentasjon. Har du evnen til å formidle noe på en forholdsvis pedagogisk måte setter vi stor pris på hjelp med å forklare hvordan folk bruker RUSK på en bedre måte!
