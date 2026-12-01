# ArgonCakeCalc

[English](README.md) · [Русский](README.ru.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Norsk bokmål](README.nb.md) · [Español](README.es.md) · [Italiano](README.it.md) · [简体中文](README.zh.md) · [日本語](README.ja.md)

**Kjenn de faktiske kostnadene før du oppgir en pris til kunden.**

> **Direkte demo:** [ArgonCakeCalc](https://argonstudio.github.io/ArgonCakeCalc/)
> **Lisensbetaling:** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)

ArgonCakeCalc er et kalkuleringsverktøy for konditorer. Opprett oppskrifter, hold oversikt over ingredienser og forbruksvarer, sett sammen ferdige produkter – også kaker med flere etasjer og visuell forhåndsvisning – og beregn kostnader og fortjeneste. Oppskrifter og ferdige produkter kan eksporteres som PDF.

Du velger selv lisensbeløpet. Minsteprisen for en evigvarende lisens er **5 USD**. Du kan laste ned og teste hele programmet gratis før du betaler. Se delen [Lisens, prøveperiode og betaling](#lisens-prøveperiode-og-betaling).

Du trenger ingen registrering, abonnement eller skybasert database. Oppskriftene og prisene dine blir værende i nettleseren på enheten din. Programmet kan kjøres lokalt, uten installasjon og uten internettilkobling.

## Hurtigstart

Programmet består av én HTML-fil. Det er ikke nødvendig å installere noe.

1. Åpne [ArgonCakeCalc-repositoriet på GitHub](https://github.com/Argonstudio/ArgonCakeCalc), og gå til filen [`ArgonCakeCalc.html`](ArgonCakeCalc.html).
2. Klikk på nedlastingsikonet (**Download raw file**) på filsiden, og lagre filen i en mappe der den skal ligge fast.
3. Åpne den lagrede filen i en moderne nettleser på datamaskinen, nettbrettet eller smarttelefonen.

Filen inneholder programmet, alle oversettelsene av grensesnittet, stilarkene og skriftene som brukes i PDF-filer. Etter nedlasting kan den fungere uten internettilkobling.

Vil du helst slippe å laste ned noe? Åpne [ArgonCakeCalc-nettstedet](https://argonstudio.github.io/ArgonCakeCalc/shop/). På en stabil HTTPS-adresse kan programmet også klargjøres for bruk uten nett etter første innlasting.

Grensesnittet åpnes på engelsk. Du kan bytte til russisk, fransk, tysk, norsk bokmål, spansk, italiensk, forenklet kinesisk eller japansk direkte i programmet.

For utviklere: Programmet kan tilpasses og bygges på nytt. Se [DEVELOPMENT.md](DEVELOPMENT.md) (bare på engelsk). En AI-kodeassistent kan hjelpe deg med å utforske koden og gjøre endringer.

> [!WARNING]
> **Dataene lagres i nettleseren, ikke i HTML-filen.** Hvis du flytter eller gir filen nytt navn, bytter nettleser, sletter nettleserdata eller bruker privat modus, kan du miste tilgangen til oppskriftene og prisene dine. Oppbevar filen på ett fast sted, åpne den alltid i samme nettleser, og eksporter en JSON-sikkerhetskopi regelmessig.

## Hva programmet kan gjøre

- **Materialer.** Hold oversikt over ingredienser, dekor, emballasje og forbruksvarer. Angi pakkepris, mengde i pakken, måleenhet, kategori og eventuell tetthet. Gram, kilogram, milliliter og liter støttes. Masse og volum konverteres bare når tettheten er kjent; stykk konverteres aldri automatisk til vekt.
- **Oppskrifter og komponenter.** Opprett oppskrifter med utbytte, svinn, instruksjoner og ingredienslinjer. En komponent kan være et materiale eller en annen oppskrift. Nøstede oppskrifter brytes ned til opprinnelige materialer, og like komponenter samles i én handleliste. Avhengige oppskrifter og produkter beregnes på nytt når en materialpris endres.
- **Produktbygger.** Sett sammen ferdige produkter av kakebunner, fyll, kremer, dynking, glasur, dekor og emballasje. Lagre produkter, kopier dem som maler og sammenlign salgspriser.
- **Full kostnad.** Legg til arbeid, strøm, levering, emballasje, andre utgifter og en reserve for svinn. Angi påslag, ønsket margin og eventuelt minste fortjeneste. Bare den faktisk brukte delen av en pakke regnes med i kostnaden.
- **Skalering.** Beregn oppskriften på nytt for ønsket utbytte eller diameter og høyde på en rund kake. Ingredienslinjer kan skaleres proporsjonalt, etter areal, holdes faste eller rundes opp til hele stykk. Kakens geometri er et hjelpsomt anslag, ikke en ingeniørberegning av styrke eller mattrygghet.
- **PDF, handleliste og sikkerhetskopi.** Eksporter PDF med ingredienser, råvarer, instruksjoner, kostnad, anbefalt pris og mål. Last ned en handleliste og lagre en fullstendig JSON-sikkerhetskopi.

## Din første beregning

Ved første oppstart kan du begynne med et tomt arbeidsområde eller bruke en fiktiv demo. Demoens priser er eksempler og gjenspeiler ikke faktiske markedspriser.

1. Legg inn de faktiske innkjøpsprisene dine.
2. Opprett en oppskrift, og angi utbytte og svinn.
3. Sett sammen et produkt, og angi mål eller antall porsjoner.
4. Legg til arbeid, strøm, emballasje og andre kostnader.
5. Sammenlign salgsprisen beregnet med påslag og ønsket margin.
6. Eksporter PDF og handleliste, og lagre deretter en JSON-sikkerhetskopi.

## Slik beregnes prisene

- Utbytte etter svinn = angitt utbytte × prosentandelen som er igjen etter svinn.
- Pris med påslag = full kostnad × (1 + påslag % ÷ 100).
- Pris etter ønsket margin = full kostnad ÷ (1 − margin % ÷ 100).
- Anbefalt pris rundes opp til presisjonen for den valgte valutaen.
- Mellomresultater rundes ikke av på forhånd.
- Oppskrifter som inngår i andre oppskrifter, brytes ned til mengdene av de opprinnelige materialene.
- På handlelisten rundes pakker opp; i kostnaden tas bare den delen som faktisk er brukt, med.
- Valg av valuta endrer bare valutasymbol og presisjon. Det utføres ingen valutakonvertering.

Formlene og forutsetningene er beskrevet i [beregningsreglene](docs/CALCULATIONS.md).

## Dataene dine og sikkerhetskopier

Materialer, oppskrifter, produkter og innstillinger lagres i nettleserens IndexedDB, separat for hver nettstedsadresse eller filplassering. Språket i grensesnittet lagres i en liten lokal innstilling. Det finnes ingen konto, analysefunksjoner, skjult skysynkronisering eller oppskriftsdatabase på en server. Ingenting sendes noe sted uten at du selv gjør noe.

Eksporter JSON-sikkerhetskopier regelmessig, og alltid før du flytter eller gir HTML-filen nytt navn. Sletting av nettleserdata, privat nettlesing, endring av nettstedsadresse, flytting av filen eller tap av enheten kan gjøre den lokale databasen utilgjengelig. En stabil HTTPS-adresse er mer pålitelig ved regelmessig bruk. Varig lagring i nettleseren erstatter ikke sikkerhetskopier.

## Begrensninger

PDF-filer opprettes på enheten din, uten utskriftsdialog og uten opplasting til en server. Latinske og kyrilliske tegn samt kinesisk og japansk støttes. Skriftene for kinesisk og japansk gjør programfilen større. Emoji og sjeldne tegn som ikke støttes, kan vises som `?` i PDF-filer.

Programmet har ikke lagerstyring, skattefunksjoner, valutakonvertering, ordrehåndtering, skykontoer, synkronisering mellom enheter eller tekniske beregninger av kakens strukturelle sikkerhet. Kontroller resultatet selv før du bruker det i produksjonen eller oppgir en pris til kunden.

## Lisens, prøveperiode og betaling

ArgonCakeCalc distribueres under **ArgonCakeCalc Commercial Source-Available License, versjon 1.1**. Kildekoden er offentlig tilgjengelig for innsyn, men offentlig tilgang gir ikke tillatelse til å distribuere, overføre eller publisere endrede versjoner for tredjeparter. Du kan endre programmet til personlig bruk.

Før betaling kan du laste ned og bruke hele programmet gratis i **én (1) måned** for å vurdere funksjonene og om det passer til dine behov. Programmet er tilgjengelig umiddelbart; aktiveringsnøkkel eller kontobekreftelse er ikke nødvendig.

Etter vellykket betaling anses den ikke-eksklusive lisensen som tildelt umiddelbart. Du velger selv lisensbeløpet, fra **5 USD**. Betalingsleverandøren kan vise beløpet i en annen valuta; kontroller beløpet som vises før du bekrefter betalingen.

Beløpet du velger, regnes som bevisst valgt og refunderes ikke bare fordi du ombestemmer deg eller slutter å bruke programmet. Etter at lisensen er gitt, vurderes refusjon bare ved dobbeltbelastning, teknisk feil i betalingssystemet eller et annet tilfelle som uttrykkelig følger av gjeldende lov. Send henvendelsen til `voit.ne@gmail.com`, og oppgi betalingsdato, beløp, betalerens e-postadresse og betalingsreferansen fra Lava.top.

Programmet leveres **«SOM DET ER» (AS IS)**. Utvikleren garanterer ikke at det oppfyller bestemte forventninger, forretningsprosesser eller brukerens tiltenkte formål, og er i den grad loven tillater det, ikke ansvarlig for skade på virksomhet, omsetning, fortjeneste, data, omdømme eller drift. Brukeren er selv ansvarlig for å kontrollere programmet og avgjøre om det passer til egne behov.

Les [LICENSE](LICENSE), [NOTICE](NOTICE), [ADDITIONAL_TERMS.md](ADDITIONAL_TERMS.md) og [lisensene for tredjepartskomponenter](THIRD_PARTY.md).

## Selger og brukerstøtte

- **Selger / rettighetshaver:** Ivan Voitkov
- **Programvareprodukt:** ArgonCakeCalc
- **Betalingsformål:** tildeling av en ikke-eksklusiv rett til å bruke programvaren under en kommersiell lisens
- **Brukerstøtte og henvendelser:** `voit.ne@gmail.com`
- **Betalingsside:** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)
- **Tjenestens nettsted:** https://argonstudio.github.io/ArgonCakeCalc/shop/

Betalingen er en lisensavgift, ikke en donasjon. Betalingssiden leveres av Lava.top; de fullstendige vilkårene står i [LICENSE](LICENSE).

## Forfatter

**Ivan Voitkov** · [forfatterens nettsted](https://argon-studio.ru/) · [GitHub](https://github.com/Argonstudio) · [prosjektets repositorium](https://github.com/Argonstudio/ArgonCakeCalc)

ChatGPT (OpenAI) er medforfatter. Takk til utviklerne av dette bemerkelsesverdige verktøyet.
