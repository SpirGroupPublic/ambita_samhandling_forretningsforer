---
title: "Restanse - Arrears"
layout: default
---

<div class="language-content lang-en" markdown="1">

# Arrears

> **Draft – first iteration.** This is not a final API specification. Ambita has proposed these messages because we deliver the data to the broker and Vitec Next. Fields may still change.

The broker needs to know about outstanding arrears on the unit before settling the sale. Ambita sends an arrears request to the accountant on behalf of the broker, and the accountant responds with outstanding amounts, payment information and any debt collection cases.

<div class="mermaid">
flowchart LR
  ambita([AMBITA]) --> arrearsReq["7.1.0<br/>Arrears request"]
  arrearsReq --> accountant([ACCOUNTANT])
  accountant --> arrearsRes["7.2.0<br/>Arrears result"]
  arrearsRes --> ambita

classDef actor fill:#ffcc00,stroke:#0a0f0f,stroke-width:1px,color:#000;
classDef request fill:#00ccff,stroke:#0a0f0f,stroke-width:1px,color:#000;
classDef response fill:#33dd33,stroke:#0a0f0f,stroke-width:1px,color:#000;
class ambita,accountant actor;
class arrearsReq request;
class arrearsRes response;
</div>

## When the request is sent

The request is sent when all of these are met:

* Arrears requests are enabled at Ambita for the accountant.
* The sales message has been sent and processed: `salgsmeldingfullfort` has been received, or Ambita has marked the sales message as completed (no right of first refusal or board approval, or these are not handled by the accountant).
* If the accountant handles board approval and/or right of first refusal, these are clarified: `statusStyregodkjenning` and `statusForkjopsrett` are set in `salgsmeldingfullfort`. If they are not handled by the accountant (`handteresAvForretningsforer: false`), this does not apply.

The request is sent automatically when the transfer date is reached. If the transfer date changes ([change transfer date](endring-overdragelsesdato.md)), the request is moved accordingly. The broker can also order arrears manually as soon as the conditions above are met.

Each request has its own `ordreId`. The latest result received is the one that applies.

## Arrears request

```json
{
  "type": "restanse",
  "ordreId": "7a1c2f90-5b3e-4c1d-9f2a-1e8b7c6d5e4f",
  "estateId": "8227867c-7cee-45dd-b7dd-63d2f93bce23",
  "oppdragsnummer": "8-0148/26",
  "registerenhet": {
    "type": "matrikkel",
    "ident": "3802-71-119-0-21"
  },
  "bestiller": {
    "id": "TBF",
    "navn": "Broker Doe",
    "epost": "tbf@domene.no",
    "telefon": "79119911"
  },
  "meglerkontor": {
    "orgnr": "987654323",
    "avdelingsnr": "3",
    "navn": "Avdeling3",
    "adresse": {
      "gateadresse": "Testvei 3",
      "postnummer": "0030",
      "poststed": "OSLO"
    },
    "telefon": "12345678"
  },
  "kontaktperson": {
    "id": "AO",
    "navn": "Anne Olsen",
    "epost": "aol@domene.no",
    "telefon": "12548630"
  },
  "salgsmeldingOrdreId": "60dbe743-3edf-44f4-92e5-0922dd82ba6e"
}
```

### Additional fields specific for arrears requests

For common request fields see [boliginformasjon](boliginformasjon.md#request-fields-that-are-in-all-requests)

* salgsmeldingOrdreId - Reference to the sales message order ID, so the accountant can link the request to the ownership transfer case

## Arrears result

The result contains all outstanding claims, due or not yet due, calculated for the date in `beregnetDato`. The latest result received is the one that applies.

```json
{
  "ordreId": "7a1c2f90-5b3e-4c1d-9f2a-1e8b7c6d5e4f",
  "type": "restanseresultat",
  "forretningsforer": {
    "navn": "UNTL",
    "adresse": {
      "gateadresse": "Postboks 112 Lier",
      "postnummer": "0501",
      "poststed": "Oslo"
    },
    "epost": "post@kunde.no",
    "epostRestanse": "restanse@kunde.no"
  },
  "klient": {
    "klienttype": "Borettslag tilknyttet",
    "organisasjonsnavn": "Skauen Borettslag",
    "organisasjonsnummer": "948677202"
  },
  "levert": "2026-11-01T06:15:03.7537667+00:00",
  "referanse": "622/1",
  "eierform": "Andelseier",
  "beregnetDato": "2026-11-01",
  "merknad": "Standard text from the accountant about arrears.",
  "restanserBoligselskap": {
    "krav": [
      {
        "kravtype": "hjemmelskrav",
        "kategori": "felleskostnader",
        "fakturanummer": "100234",
        "fakturadato": "2026-09-15",
        "forfallsdato": "2026-10-01",
        "utestaende": 3800.00
      },
      {
        "kravtype": "annet",
        "fakturanummer": "100235",
        "fakturadato": "2026-09-15",
        "forfallsdato": "2026-10-01",
        "utestaende": 450.00
      },
      {
        "kravtype": "annet",
        "kategori": "energi",
        "beskrivelse": "Fjernvarme 3. kvartal",
        "fakturanummer": "100411",
        "fakturadato": "2026-10-05",
        "forfallsdato": "2026-10-20",
        "utestaende": 1562.50
      }
    ],
    "betalingsinformasjon": {
      "totalsum": 5812.50,
      "kontonummer": "15032012345",
      "kid": "0012345678927"
    }
  },
  "inkasso": {
    "saker": [
      {
        "saksnummer": "INK-2026-0042",
        "utestaendeBoligselskap": 4250.00,
        "inkassoselskap": {
          "navn": "Inkasso AS",
          "telefon": "22000000",
          "epost": "post@inkasso.no"
        }
      }
    ]
  },
  "gebyrerForretningsforer": [
    {
      "gebyrtype": "eierskiftegebyr",
      "beskrivelse": "Gebyr eierskifte",
      "fakturanummer": "200118",
      "belop": 5000.00
    }
  ]
}
```

### Response fields specific for arrears results

* beregnetDato - The date the arrears are calculated for
* merknad - Standard text from the accountant, shown to the broker (optional)
* restanserBoligselskap - Outstanding claims to the housing company
  * krav - Outstanding claims, e.g. common costs, energy and capital calls (can be empty)
  * betalingsinformasjon - Payment information for the housing company
* inkasso - Debt collection cases (optional, only present when claims have been sent to debt collection)
* gebyrerForretningsforer - Fees owed to the accountant (optional)

#### restanserBoligselskap.krav

* kravtype - `hjemmelskrav` or `annet`
* kategori - Category, e.g. `felleskostnader`, `energi` or `kapitalinnkalling` (optional)
* beskrivelse - Description from the accountant's system (optional)
* fakturanummer - Invoice number in the accountant's system
* fakturadato - Invoice date
* forfallsdato - Due date
* utestaende - Remaining amount to pay on the claim in NOK (partial payment is supported)

#### betalingsinformasjon

* totalsum - Sum of `utestaende` for all claims the broker is to pay. Claims under debt collection are not included
* kontonummer - Account number (11 digits)
* kid - KID for the combined payment (optional)

The broker pays all claims to the housing company as one combined payment. The accountant distributes the payment between the claims.

#### inkasso.saker

* saksnummer - Case number at the debt collection company
* utestaendeBoligselskap - Amount outstanding to the housing company in the case, in NOK (optional)
* inkassoselskap - Debt collection company: navn, telefon (optional) and epost (optional)

Claims under debt collection are only listed here and are settled directly with the debt collection company.

#### gebyrerForretningsforer

* gebyrtype - One of `forhandsutlysingsgebyr`, `eierskiftegebyr`, `administrasjonsgebyr`, `noteringsgebyr` or `transportgebyr`
* beskrivelse - Free text (optional)
* fakturanummer - Invoice number in the accountant's system
* belop - Amount in NOK

If the arrears cannot be delivered electronically, the accountant responds with a [feil](feilmeldinger.md) message instead, e.g. code 33 `manuellBehandling`.

</div>

<div class="language-content lang-no" lang="no" markdown="1">

# Restanse

> **Utkast – første iterasjon.** Dette er ikke en endelig API-spesifikasjon. Ambita har laget forslaget fordi vi skal levere dataene til megler og Vitec Next. Felt kan fortsatt endres.

Megler må vite om det er utestående restanse på enheten før oppgjøret. Ambita sender en restanseforespørsel til forretningsfører på vegne av megler, og forretningsfører svarer med utestående beløp, betalingsinformasjon og eventuelle inkassosaker.

<div class="mermaid">
flowchart LR
  ambita([AMBITA]) --> arrearsReq["7.1.0<br/>Bestilling: restanse"]
  arrearsReq --> accountant([FORRETNINGSFØRER])
  accountant --> arrearsRes["7.2.0<br/>Svar: restanseresultat"]
  arrearsRes --> ambita

classDef actor fill:#ffcc00,stroke:#0a0f0f,stroke-width:1px,color:#000;
classDef request fill:#00ccff,stroke:#0a0f0f,stroke-width:1px,color:#000;
classDef response fill:#33dd33,stroke:#0a0f0f,stroke-width:1px,color:#000;
class ambita,accountant actor;
class arrearsReq request;
class arrearsRes response;
</div>

## Når forespørselen sendes

Forespørselen sendes når alt dette er oppfylt:

* Restanse er aktivert hos Ambita for forretningsfører.
* Salgsmeldingen er sendt og behandlet: `salgsmeldingfullfort` er mottatt, eller Ambita har satt salgsmeldingen som fullført (uten forkjøpsrett eller styregodkjenning, eller der disse ikke håndteres av forretningsfører).
* Håndterer forretningsfører styregodkjenning og/eller forkjøpsrett, må disse være avklart: `statusStyregodkjenning` og `statusForkjopsrett` er satt i `salgsmeldingfullfort`. Håndteres de ikke av forretningsfører (`handteresAvForretningsforer: false`), gjelder ikke kravet.

Forespørselen sendes automatisk når overtakelsesdatoen er nådd. Endres overtakelsesdatoen ([endring overdragelsesdato](endring-overdragelsesdato.md)), flyttes utsendingen tilsvarende. Megler kan også bestille restanse manuelt så snart forutsetningene over er oppfylt.

Hver forespørsel har egen `ordreId`. Siste mottatte resultat er gjeldende.

## Forespørsel om restanse

```json
{
  "type": "restanse",
  "ordreId": "7a1c2f90-5b3e-4c1d-9f2a-1e8b7c6d5e4f",
  "estateId": "8227867c-7cee-45dd-b7dd-63d2f93bce23",
  "oppdragsnummer": "8-0148/26",
  "registerenhet": {
    "type": "matrikkel",
    "ident": "3802-71-119-0-21"
  },
  "bestiller": {
    "id": "TBF",
    "navn": "Broker Doe",
    "epost": "tbf@domene.no",
    "telefon": "79119911"
  },
  "meglerkontor": {
    "orgnr": "987654323",
    "avdelingsnr": "3",
    "navn": "Avdeling3",
    "adresse": {
      "gateadresse": "Testvei 3",
      "postnummer": "0030",
      "poststed": "OSLO"
    },
    "telefon": "12345678"
  },
  "kontaktperson": {
    "id": "AO",
    "navn": "Anne Olsen",
    "epost": "aol@domene.no",
    "telefon": "12548630"
  },
  "salgsmeldingOrdreId": "60dbe743-3edf-44f4-92e5-0922dd82ba6e"
}
```

### Tilleggsfelter for restanse

Felles felter for forespørsler er beskrevet under [boliginformasjon](boliginformasjon.md#request-fields-that-are-in-all-requests)

* salgsmeldingOrdreId – referanse til salgsmelding-ordren, slik at forretningsfører kan koble forespørselen til eierskiftesaken

## Restanseresultat

Resultatet inneholder alle utestående krav, forfalte og ikke forfalte, beregnet for datoen i `beregnetDato`. Siste mottatte resultat er gjeldende.

```json
{
  "ordreId": "7a1c2f90-5b3e-4c1d-9f2a-1e8b7c6d5e4f",
  "type": "restanseresultat",
  "forretningsforer": {
    "navn": "UNTL",
    "adresse": {
      "gateadresse": "Postboks 112 Lier",
      "postnummer": "0501",
      "poststed": "Oslo"
    },
    "epost": "post@kunde.no",
    "epostRestanse": "restanse@kunde.no"
  },
  "klient": {
    "klienttype": "Borettslag tilknyttet",
    "organisasjonsnavn": "Skauen Borettslag",
    "organisasjonsnummer": "948677202"
  },
  "levert": "2026-11-01T06:15:03.7537667+00:00",
  "referanse": "622/1",
  "eierform": "Andelseier",
  "beregnetDato": "2026-11-01",
  "merknad": "Standardtekst fra forretningsfører om restanse.",
  "restanserBoligselskap": {
    "krav": [
      {
        "kravtype": "hjemmelskrav",
        "kategori": "felleskostnader",
        "fakturanummer": "100234",
        "fakturadato": "2026-09-15",
        "forfallsdato": "2026-10-01",
        "utestaende": 3800.00
      },
      {
        "kravtype": "annet",
        "fakturanummer": "100235",
        "fakturadato": "2026-09-15",
        "forfallsdato": "2026-10-01",
        "utestaende": 450.00
      },
      {
        "kravtype": "annet",
        "kategori": "energi",
        "beskrivelse": "Fjernvarme 3. kvartal",
        "fakturanummer": "100411",
        "fakturadato": "2026-10-05",
        "forfallsdato": "2026-10-20",
        "utestaende": 1562.50
      }
    ],
    "betalingsinformasjon": {
      "totalsum": 5812.50,
      "kontonummer": "15032012345",
      "kid": "0012345678927"
    }
  },
  "inkasso": {
    "saker": [
      {
        "saksnummer": "INK-2026-0042",
        "utestaendeBoligselskap": 4250.00,
        "inkassoselskap": {
          "navn": "Inkasso AS",
          "telefon": "22000000",
          "epost": "post@inkasso.no"
        }
      }
    ]
  },
  "gebyrerForretningsforer": [
    {
      "gebyrtype": "eierskiftegebyr",
      "beskrivelse": "Gebyr eierskifte",
      "fakturanummer": "200118",
      "belop": 5000.00
    }
  ]
}
```

### Felter i restanseresultatet

* beregnetDato – datoen restansen er beregnet for
* merknad – standardtekst fra forretningsfører som vises megler (valgfritt)
* restanserBoligselskap – utestående krav til boligselskapet
  * krav – utestående krav, f.eks. felleskostnader, energi og kapitalinnkallinger (kan være tom)
  * betalingsinformasjon – betalingsinformasjon for boligselskapet
* inkasso – inkassosaker (valgfritt, bare med når krav er sendt til inkasso)
* gebyrerForretningsforer – gebyrer til forretningsfører (valgfritt)

#### restanserBoligselskap.krav

* kravtype – `hjemmelskrav` eller `annet`
* kategori – kategori, f.eks. `felleskostnader`, `energi` eller `kapitalinnkalling` (valgfritt)
* beskrivelse – varebeskrivelse fra fagsystemet (valgfritt)
* fakturanummer – fakturanummer i fagsystemet
* fakturadato – fakturadato
* forfallsdato – forfallsdato
* utestaende – gjenstående å betale på kravet i NOK (delbetaling støttes)

#### betalingsinformasjon

* totalsum – sum av `utestaende` for alle krav megler skal betale. Krav under inkasso er ikke med
* kontonummer – kontonummer (11 siffer)
* kid – KID for samlet innbetaling (valgfritt)

Megler betaler alle krav til boligselskapet samlet. Forretningsfører fordeler innbetalingen på kravene.

#### inkasso.saker

* saksnummer – saksnummer hos inkassoselskapet
* utestaendeBoligselskap – utestående til boligselskapet i saken, i NOK (valgfritt)
* inkassoselskap – inkassoselskap: navn, telefon (valgfritt) og epost (valgfritt)

Krav under inkasso listes bare her og gjøres opp direkte med inkassoselskapet.

#### gebyrerForretningsforer

* gebyrtype – en av `forhandsutlysingsgebyr`, `eierskiftegebyr`, `administrasjonsgebyr`, `noteringsgebyr` eller `transportgebyr`
* beskrivelse – fritekst (valgfritt)
* fakturanummer – fakturanummer i fagsystemet
* belop – beløp i NOK

Kan restansen ikke leveres elektronisk, svarer forretningsfører med en [feil](feilmeldinger.md)-melding i stedet, f.eks. kode 33 `manuellBehandling`.

</div>
