# Hvem er denne artikkelen for?

Utviklere som ønsker å skrive en modul som legger til funksjonalitet eller endrer noe i brukergrensesnittet til RBKweb.

# RUSKUI

Når man lager en modul til RUSK må man implementerere et interface som heter `ExtensionModule`. Det letteste er nok å arve fra `ModuleBase` som kommer med noen grunnleggende ting for deg. En av metodene man kan override heter init, og kalles når modulen din skal initialisere seg - på de sidene den har bedt om å bli kjørt på.

Dersom du ønsker å gjøre endringer på RBKweb-grensesnittet er dette stedet hvor du kan gjøre en del av det. Fra init returnerer man et RUSKUI-objekt som sier noe om endringene du ønsker å gjøre. Et RUSKUI-objekt kan i skrivende stund bidra med tre ting; *Hurtigtaster*, *CSS* og *menyvalg*.

## Hurtigtaster

Dersom modulen din skal legge til noen hurtigtaster, vil RUSKUI sin `ExtractHotkeys`-funksjon hjelpe deg. Den henter ut hurtigtaster fra modulkonfigurasjonen som blir gitt til init()-funksjonen. Disse hurtigtastene blir definert i `configSpec`-funksjonen vha. `WithHotkey`. For et komplett eksempel, se `EM_KeyboardNavigation.ts`, som definerer flere hurtigtaster. init()-funksjonen til denne modulen bryr seg utelukkende om dette:

```
    init = (cfg: ModuleConfiguration) => {
        super.init(cfg);

        let ui = new RUSKUI();
        ui.ExtractHotkeys(cfg);

        return ui;
    }
```

Det tredje og siste elementet som trengs for å tilby hurtigtaster er en invoke-funksjon på modulen. Denne blir kalt opp med navnet på hurtigtasten som er trykket, og må returnere en boolean som sier om vi skal kjøre preventDefault() på keydown-eventen.

## CSS

Flere moduler setter inn CSS for å legge til eller endre ting på RBKweb. Her er det igjen flere elementer som bidrar til en helhet. Først trenger man en CSS-fil for modulen, lagret i `dist\data`-directoriet i RUSK-prosjektet. Eksempelvis bruker modulen EM_HighlightColor.ts sin fil highlightColor.css for å utheve søkeresultater o.l.:

```
b.RUSKHighlightColor {
    color: var(--RUSKHighlightColor) !important;
}
```

Det viktigste å legge merke til her er at det brukes en CSS property (--RUSKHighlightColor) for å sette inn en variabel i stylesheet som benyttes. Denne defineres i RUSKUI-objektet som modulen produserer i sin init()-funksjon:

```
    init = (cfg:ModuleConfiguration) => {
        super.init(cfg);

        let ui = new RUSKUI();
        ui.FetchCSS('highlightColor.css', new Map<string, string>([
            ['--RUSKHighlightColor', cfg.GetSetting('HighlightColor') as string]
        ]));
        return ui;
    }
```

Her ser vi at man bruker RUSKUI sin `FetchCSS`-metode for å hente innholdet i CSS-fila fra disk, og samtidig sette CSS property til en verdi hentet fra konfigurasjonen (som dermed gjør at brukeren kan endre denne fargen uten at vi trenger å tukle med CSSen manuelt).

**Merk** at CSS properties må starte med '--'. Tror jeg ihvertfall. Så det er lagt inn en liten guard på dette.

## Menyvalg

Vi kan legge inn menyvalg på hovedmenyen til RBKweb til venstre under RUSK-headingen ved å bruke RUSKUI. Modulen EM_ConfigUI.ts eksisterer f.eks. kun for å legge til menyvalget som gjør at man kan ta opp konfigurasjonsgrensesnittet. Slik legger den til INNSTILLINGER-menyvalget i denne menyen:

```
    init(cfg: ModuleConfiguration): RUSKUI {
        super.init(cfg);

        let ui = new RUSKUI();
        ui.FetchCSS('configOverlay.css');
        ui.AddMenuItem('INNSTILLINGER', 0, this.displayConfigOverlay, this);
        return ui;
    }
```

Det er selvfølgelig `AddMenuItem`-funksjonen som er vesentlig her. Den tar inntil fire parametre:

- En "etikett", altså hva som skal stå i selve menyvalget.
- Sort order. Lavere tall betyr tidligere i rekkefølgen. Forutsigbarhet er et pluss her. La oss være enige om rekkefølgen.
- Funksjonen som skal kalles når brukeren trykker menyvalget.
- Optional parameter - dersom det oppgis, brukes det som context for funksjonen når den kjører. Dette kan være nødvendig fordi "this" er uforutsigbar under kjøring av javascript events.

# Future

Det kan komme flere ting i RUSKUI-objektet, samt flere alternative måter å sette opp ting på, hvis det skulle være ønskelig.