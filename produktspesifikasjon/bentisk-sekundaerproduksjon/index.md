---
title: "Bentisk sekundærproduksjon"
updated: "2026-12-04"
organization: "Havforskningsinstituttet"
logo: "https://register.geonorge.no/data/organizations/971349077_hi_liten.png"
---

# Produktspesifikasjon: Bentisk sekundærproduksjon

*Den tematiske datasettserien «Produktivitet – Bentisk sekundærproduksjon» består av datasett med modellert sekundærproduksjon (årlig produksjon i kilojoule per kvadratmeter) fra innsamlingsredskapene grabb og bomtrål, som tematiske datasett med og uten kolonidannende dyr i områdene som er undersøkt av MAREANO-programmet. 

Datasettserien består av to datasett: 

Bentisk sekundærproduksjon (produksjonsdata) bomtrål

Bentisk sekundærproduksjon (produksjonsdata) grabb

I tillegg til bomtrål og grabb blir det også tatt bunnprøver med bentisk slede. Det er ikke beregnet bentisk sekundærproduksjon fra slede fordi det ikke er representativt.*

**Nøkkelord:** Bentisk sekundærproduksjon, kolonidannende dyr, mareano, havbunn, energiflyt næringsnett økosystemmodeller, marin areal- og miljøplanlegging, sårbarhetsanalyser, Vurdering av effekter av aktiviteter på havbunnen, Havområder, Natur

**Emnekategorier:** Biologisk mangfold

**Geografisk område**:
Norske havområder

**Tidsmessig utstrekning**:

- **Tidsperiode**:
  - **Fra**: 2025-03-07
  - **Til**: 2026-11-17

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 2025-03-07<br>
> **Endret dato:** 2026-11-17<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Havforskningsinstituttet, [mona.maria.fuhrmann@hi.no](mailto:mona.maria.fuhrmann@hi.no)

## Om produktet Bentisk sekundærproduksjon


> **Romlig representasjonstype:** Vektor<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/artsmangfold/bentisk_primaerproduksjon><br>
> **Kontaktinformasjon:** Havforskningsinstituttet, [mona.maria.fuhrmann@hi.no](mailto:mona.maria.fuhrmann@hi.no)
>
> **Romlig oppløsning:**
>
> **Ekvivalent målestokk**: 50000
>
> **Begrensninger:**
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: Creative Commons BY 4.0 (CC BY 4.0)
> - **Lisenslenke**: <https://creativecommons.org/licenses/by/4.0/>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Forskning og forvaltning.

### Bruksområde

Datasettet kan brukes som et verktøy for marin areal- og miljøplanlegging, sårbarhetsanalyser og i forbindelse med å vurdere effekter av aktiviteter på havbunnen. Dataene finner applikasjon i økosystem-modeller og næringsnett-analyser der energiflyten er av særlig interesse.

## Omfang

### Hele datasettet

**Nivå**: dataset

**Nivåbeskrivelse**: Gjelder hele datasettet. Hvis omfang ikke er oppgitt under en overskrift, gjelder teksten for hele datasettet og alle leveranser

## Datakvalitet

**Nivå**: series

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 65

## Datafangst og produksjon

Sekundærproduksjon er beregnet for prøver fra hver lokalitet (stasjon) ved å bruke en empirisk modell utviklet av Brey (2001, 2012). Denne modellen bruker kunstige nevrale nettverk (ANN) for å estimere produktivitet (P/B y-1) fra følgende parametere: gjennomsnittlig kroppsmasse i energi (joule), gjennomsnittlig årlig bunnvanntemperatur (°C), dybde (m) og artsparametere: Taksonomiske, funksjonelle og miljømessige parametere, samt en markør for kommersiell utnyttelse. Modellen er implementert i R-pakken BenthicPro (version 1.0., Andresen & Brey 2018). Basis for produksjonsberegninger er bentisk biomasse fra prøver tatt med grabb og bomtrål. Gjennomsnittlig kroppsmasse for hver takson per stasjon er beregnet ved å dele biomasse på dens forekomst (tetthet) og konvertert til energi (kJ per gram våtvekt) ved hjelp av tilgjengelige konverteringsfaktorer fra Brey sin publiserte database (Brey et al. 2010), og en nyere database kompilert av Gogina et al. (2022). Der ingen konverteringsfaktor var tilgjengelig på artsnivå, er konverteringsfaktoren for den neste høyere taksonomiske rang brukt, mest på familienivå. Informasjon om taksonomi og funksjonelle egenskaper brukt som inputparametere er samlet fra litteraturen og onlineressurser, blant annet «Arctic trait database» (Degen et al. 2019). For børstemark er publikasjoner av Fauchald (1979) og den oppdaterte versjonen av Jumars et al. (2015) brukt til å samle informasjon om fôringsatferd. For marine isopoder er i tillegg informasjon fra <https://bmig.org.uk/species/> samlet inn. Se under «lenker» i produktarket for mer informasjon. Markøren for kommersiell utnyttelse er alltid satt til null, siden ingen av artene har blitt kommersielt utnyttet. Dybde er fartøyets målinger av dyp ved prøvetagningslokaliteten. Gjennomsnittlig årlig bunntemperatur fra 2006-2020 kommer fra SVIM modellen i Barentshavet (4 km oppløsning), se Lien et al. (2014) for detaljer. Modellen dekker ikke alle kystnære stasjoner, så for disse stasjonene er det tatt verdier fra nærmeste stasjon. 
Bentisk produksjon (P) er så beregnet fra P = P/B (y-1) * B (kJ m-1 y-1) for hver taxon på hver stasjon. Totale produksjonsestimater per stasjon er gitt som summen av produksjonen av alle taxa på hver stasjon. P/B-verdier per stasjon er beregnet fra summert produksjon over summert Biomasse (P/B).

Pelagiske dyr, meiofauna og juvenile dyr ble ekskludert fra produksjonsestimater. For kolonidannende dyr er det ikke mulig å bestemme individuell kroppsmasse, og produksjonsbergening innebærer en del usikkerhet. I tillegg er skorpedannende dyr ofte knust. Fragmenter er som regel ekskludert fra beregningene. For hele kolonier, for eksempel koralldyr, er antall beregnet fra antall tellbare kolonier, eller satt til 1 om antall ikke er tilgjengelig. For grabbprøver er det rapportert lite kolonidyr, men for bomtrålprøver utgjør disse dyrene en større del av biomassen. Med hensyn til usikkerheten er bentisk primærproduksjon rapportert både med og uten kolonidannende dyr for begge redskaper.

## Vedlikehold

**Vedlikeholdsfrekvens**: Etter behov

**Status**: Kontinuerlig oppdatert

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| Geonorge filnedlastning |  | GEONORGE:FILEDOWNLOAD | GML |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 2026-11-23

**språk**: nor

**Kontakt**:

- **Organisasjon**: Havforskningsinstituttet
- **Kontaktperson**: datahjelp@hi.no
- **Logo**: <https://register.geonorge.no/data/organizations/971349077_hi_liten.png>
- **Epost**: datahjelp@hi.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: 1b119adb-7c31-4b78-92b3-73e238008870
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/1b119adb-7c31-4b78-92b3-73e238008870>

## Tilleggsinformasjon

Sekundærproduksjon er beregnet for prøver fra hver lokalitet (stasjon) ved å bruke en empirisk modell utviklet av Brey (2001, 2012). Denne modellen bruker kunstige nevrale nettverk (ANN) for å estimere produktivitet (P/B y-1) fra følgende parametere: gjennomsnittlig kroppsmasse i energi (joule), gjennomsnittlig årlig bunnvanntemperatur (°C), dybde (m) og artsparametere: Taksonomiske, funksjonelle og miljømessige parametere, samt en markør for kommersiell utnyttelse. Modellen er implementert i R-pakken BenthicPro (version 1.0., Andresen & Brey 2018). Basis for produksjonsberegninger er bentisk biomasse fra prøver tatt med grabb og bomtrål. Gjennomsnittlig kroppsmasse for hver takson per stasjon er beregnet ved å dele biomasse på dens forekomst (tetthet) og konvertert til energi (kJ per gram våtvekt) ved hjelp av tilgjengelige konverteringsfaktorer fra Brey sin publiserte database (Brey et al. 2010), og en nyere database kompilert av Gogina et al. (2022). Der ingen konverteringsfaktor var tilgjengelig på artsnivå, er konverteringsfaktoren for den neste høyere taksonomiske rang brukt, mest på familienivå. Informasjon om taksonomi og funksjonelle egenskaper brukt som inputparametere er samlet fra litteraturen og onlineressurser, blant annet «Arctic trait database» (Degen et al. 2019). For børstemark er publikasjoner av Fauchald (1979) og den oppdaterte versjonen av Jumars et al. (2015) brukt til å samle informasjon om fôringsatferd. For marine isopoder er i tillegg informasjon fra <https://bmig.org.uk/species/> samlet inn. Se under «lenker» i produktarket for mer informasjon. Markøren for kommersiell utnyttelse er alltid satt til null, siden ingen av artene har blitt kommersielt utnyttet. Dybde er fartøyets målinger av dyp ved prøvetagningslokaliteten. Gjennomsnittlig årlig bunntemperatur fra 2006-2020 kommer fra SVIM modellen i Barentshavet (4 km oppløsning), se Lien et al. (2014) for detaljer. Modellen dekker ikke alle kystnære stasjoner, så for disse stasjonene er det tatt verdier fra nærmeste stasjon. 
Bentisk produksjon (P) er så beregnet fra P = P/B (y-1) * B (kJ m-1 y-1) for hver taxon på hver stasjon. Totale produksjonsestimater per stasjon er gitt som summen av produksjonen av alle taxa på hver stasjon. P/B-verdier per stasjon er beregnet fra summert produksjon over summert Biomasse (P/B).

Pelagiske dyr, meiofauna og juvenile dyr ble ekskludert fra produksjonsestimater. For kolonidannende dyr er det ikke mulig å bestemme individuell kroppsmasse, og produksjonsbergening innebærer en del usikkerhet. I tillegg er skorpedannende dyr ofte knust. Fragmenter er som regel ekskludert fra beregningene. For hele kolonier, for eksempel koralldyr, er antall beregnet fra antall tellbare kolonier, eller satt til 1 om antall ikke er tilgjengelig. For grabbprøver er det rapportert lite kolonidyr, men for bomtrålprøver utgjør disse dyrene en større del av biomassen. Med hensyn til denne usikkerheten presenteres bentisk sekundærproduksjon både med og uten kolonidannende dyr fra både bomtrål og grabb.

- **Produktark:** [https://register.geonorge.no/produktark/bentisk-sekundærproduksjon](https://register.geonorge.no/produktark/bentisk-sekundærproduksjon)
- **Produktside:** [mareano.no](mareano.no)
