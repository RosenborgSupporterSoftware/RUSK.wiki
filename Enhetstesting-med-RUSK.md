# Hvorfor enhetstesting?

For å ha en viss følelse av at endringer man gjør ikke stopper eksisterende kode fra å virke. Og en haug med andre grunner. 

# Hvorfor ikke TDD?

Enhver som utvikler for RUSK må gjerne benytte seg av TDD. Så langt har testingen i praksis kommet som en ettertanke. Det er i stor grad utility-klasser som har blitt enhetstestet skikkelig.

# Hva brukes for å teste?

Akkurat nå er det `jest` som benyttes for enhetstesting - sammen med noen ekstrating for å tilrettelegge for typescript. Dette er forholdsvis enkelt å forstå. Skal man teste en klasse `Foo.ts`, lager man en mappe `__tests__` i samme directory som hovedfila. Inne i denne kan man så plassere `Foo.test.ts`. Dette skal være nok til at testene plukkes opp.

# Hvordan kjører jeg enhetstestene?

Det finnes et par forskjellige måter.

## Fire and forget

For å bare se testresultatene, kjør følgende kommando:

`npm t`

Dette kjører alle tester som jest klarer å finne, og skriver ut resultatene.

## Kontinuerlig testing

`npm t -- --watch`

Dette vil sniffe etter endringer i filsystemet og kjøre relevante tester på nytt hver gang en endring gjøres i test eller kode-under-test.

## Code coverage

`npm t -- --coverage`

Her får man både code coverage output til skjerm og til mappen `coverage/` (som er lagt til .gitignore). 

Det er per nå ikke noe mål med høy code coverage i seg selv, men det kan være nyttig hvis du lurer på om det er noe kode du ikke har testet.

# Ambisjoner

Bedre tester er fint for prosjektet. Så skal man vel ikke ta av og gjøre det umulig å endre på ting. Dette kan så definitivt diskuteres.