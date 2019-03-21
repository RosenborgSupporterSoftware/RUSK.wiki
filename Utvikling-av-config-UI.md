# Hva handler dette om?

RUSK består av moduler, og disse modulene har konfigurasjon - i tidlige versjoner av RUSK har dette vært en godt skjult hemmelighet, men behovet for å la brukere konfigurere moduler presser på og dermed trenger vi en måte å gjøre dette på.

RUSK får dermed et eget grensesnitt for konfigurasjon. Dette er en applikasjon skrevet i Ember.js for å kunne lage en moderne og god brukeropplevelse. Dette betyr at man må vite en del ting for å kunne gjøre endringer i applikasjonen og få dem lagt inn i RUSK-utvidelsen.

# Hvor er kildekoden til applikasjonen?

ConfigUI er holdt separat fra kildekoden til RUSK da den krever litt bearbeidelse for å brukes. Alt ligger i `configUI`-directory i prosjektroot.

# Hva trengs for å kunne utvikle på dette?

Som Ember-app har config UI en del avhengigheter. Dette fører med seg to ting som må kjøres, i vilkårlig rekkefølge, for at ting skal virke.

Man må installere ting inne i configUI-mappa.

`npm install`

Man trenger også ember-cli installert globalt for å kunne kjøre server, deploy, installasjon av ev. nye Ember-tillegg o.l.

`ember install ember-cli --global`

Sistnevnte kan testes ved å kjøre en `ember --version` fra kommandolinja.

# Hvordan er utviklingsprosessen?

Inne i configUI-mappa kan man kjøre opp en lokal Ember-server mens man utvikler.

`ember s`

Dette kompilerer app'en, server den på `localhost:4200`, og rekompilerer / oppdaterer browser når noe endrer seg.

**MERK**: Denne webapplikasjonen kjører nå på en måte som ikke har tilgang til storage i RUSK-extension. Foreløpig løses dette ved at Ember-app merker at den kjører på dev-server og laster da inn en dummy json-fil istedenfor å hente live config-data. Denne json-fila må holdes noenlunde oppdatert manuelt for å inneholde kurrante innstillinger for moduler.

Det er foreløpig ikke gjort noe for å håndtere meldinger til/fra selve RUSK-utvidelsen når Ember-app er i utviklingsmodus.

# Hvordan gjør man automatisert testing av config UI?

Ember kommer med god støtte for testing, og hver gang man genererer en ny route, et nytt component e.l. blir det også generert en tilhørende enhetstest eller integrasjonstest. Det er en god idé at disse holdes oppdatert og faktisk tester den forventede oppførselen til config-applikasjonen, så vi kan avdekke det om noe skulle slutte å fungere.

For å kjøre testene fra cli:
`ember test`

For å åpne et browser-vindu og kontinuerlig kjøre testene ved endringer:
`ember test --server`

Man kan også se status på tester kontinuerlig om man er i utviklingsmodus (med `ember s`) og går til url `http://localhost:4200/tests`.

# Jeg har gjort endringer på Ember-app - hvordan får jeg dette inn i RUSK?

Det er satt opp et ember deploy-script for å bygge Ember-applikasjonen og stappe den inn i RUSK. Denne tar to former.

`ember deploy development`
Dette lager et utviklings-build og kopierer inn i dist-mappa til RUSK. Kjører du en RUSK fra denne mappa vil din versjon av Ember-app brukes for å vise innstillinger-vinduet. Egnet for debugging.

`ember deploy production`
Bygger en optimalisert/minified utgave og stapper i dist-mappa. Dette er måten Ember-app gjøres klar for RUSK for faktisk bruk.

# Hjelp, jeg har deployet en development build, nå er git full av rot, hva skal inn?

Pdd. er min metode for å legge inn ny utgave i RUSK:

1. Slett dist\assets\*
2. Kjør `ember deploy production` i configUI-mappa.
3. Sjekk inn endringer i dist\ i git.

# Automatisering av Ember-bygg

Pr. nå må noen kjøre en `ember deploy production` for å få bygget noe inn i dist, som så kan pakkes sammen til ny versjon av RUSK. Når vi en vakker dag skal begynne å ta Travis CI litt mer på alvor bør det vurderes å kjøre Ember bygg, testing og deploy som en del av build-scriptet så dette kan skje automatisk.