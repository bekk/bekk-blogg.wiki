# Velkommen til bekk-blogg wiki! 📚 

For å sette opp prosjektet, les [README](https://github.com/bekk/bekk-blogg)

- [Tekologi-stack](https://github.com/bekk/bekk-blogg/wiki/Bekk-blogg-wiki/#teknologi-stack)
- [Kode og struktur](https://github.com/bekk/bekk-blogg/wiki/Bekk-blogg-wiki/#kode-og-struktur)
- [Hosting av nettsiden](https://github.com/bekk/bekk-blogg/wiki/Bekk-blogg-wiki/#hosting-av-nettsiden)
- [Sanity](https://github.com/bekk/bekk-blogg/wiki/Bekk-blogg-wiki/#sanity-1)
- [Konsept og Figma](https://github.com/bekk/bekk-blogg/wiki/Bekk-blogg-wiki/#hosting-av-nettsiden)


## Teknologi-stack

- **Remix.js**: Vi benytter Remix.js, et rammeverk bygget på React, som støtter serverside-rendering.
- **CMS, Sanity**: Sanity er et headless CMS som vi valgte på grunn av sin brukervennlighet og raske oppsett.
- **Styling, Tailwind** : For styling bruker vi Tailwind CSS-rammeverket, som muliggjør rask og effektiv styling direkte i komponentene gjennom inline-styling.
-  **Linting og Kodeformattering**: ESLint benyttes til linting og Prettier til kodeformattering for å opprettholde høy kodekvalitet og konsistens.

## Kode og struktur

Vi har laget en monolittisk applikasjon, hvor både CMS og frontend er plassert i samme mappe <3 

Start applikasjonen og gå til [localhost:5137](http://localhost:5137/) for å se den lokale versjonen av nettsiden, og til [localhost:3333](http://localhost:3333) for å se den lokale versjonen av Sanity Studio. Du trenger tilgang til Sanity for å kjøre opp Sanity på prosjektet. Har du ikke tilgang spør noen på teamet :D 

### Struktur i prosjektet
Nedenfor ser du den delen av kodestrukturen du kommer til å forholde deg mest til. Kodebasen er satt opp med _feature-based mappestruktur_. 

`/web` er mappen som inneholder hele applikasjonen mens `/sanity` inneholder alt Sanity-relatert.

```
├── /web
│   ├── /app
│   │   ├── /components
│   │   ├── /features
│   │   ├── /hooks
│   │   ├── /lib
│   │   ├── /portable-text
│   │   ├── /routes
│   │   ├── /styles
│   │   ├── root.tsx
│   ├── /public
│   ├── /utils
│   │   ├── /sanity
│   ├── tailwind.config.js
├── /sanity
│   ├── /migrations
│   ├── schemas
│   ├── src
│   ├── structure
├── README.md
└── .gitignore
```

### web
**/app:** Alle de viktigste filene for applikasjonen ligger her
- **/components:** Selvstendige små til mellomstore gjenbrukbare komponenter, f.eks `Button`, `ArchiveLink`.
- **/features:** Større og mer komplekse features, f.eks `Header`, `Article`. (Les mer om dette [her](https://github.com/bekk/bekk-blogg/wiki/Bekk-blogg-wiki/#skal-en-komponent-v%C3%A6re-en-component-eller-en-feature-og-hvordan-skal-en-features-settes-opp))
- **/pages:** Inneholder alle sidene i applikasjonen, f.eks. `CalendarPage`, `CategoryPage`, `ArticleListPage`, `ArticlePage` _(Kommer snart)_
- **/hooks:** Alle custom react-hooks
- **/libs:** Inneholder felles funksjoner som brukes på tvers av sidene i prosjektet.
- **/portable-text:**
- **/routes:** Alle routene ligger her. Hver av routene returnerer en page som ligger i `/pages`.
- **/styles:** CSS-filer som inneholder globale css-klasser.
- **/root.tsx:** Rotfilen til applikasjonen

**/public:** Her lagres fonter og bilder som brukes i prosjektet.

**/utils:** Inneholder felles funksjoner som brukes på tvers av sidene i prosjektet.
- **/sanity:** Inneholder queries mot sanity og automatisk genererte sanity-typer fra sanity-skjemaene.

**tailwind.config.js:** All tailwind-konfigurasjon

### sanity
Inneholder all logikken for Sanity.

- **/migrations:** Alle migrationfiler ligger her.
- **/schemas:** Sanityskjemaer
- **/src:**
- **/structure:** Stuktur og oppsett av sanity studio

### Skal en komponent være en component eller en feature? Og hvordan skal en features settes opp?
Når du lager en komponent burde spørsmålet være "Brukes denne flere steder og er den relativt liten og ukompleks?". Hvis den gjør og er det skal den i components. Alle komponenter skal være i `camelCase`. (Er det behov for å lage undermapper for å gruppere flere komponenter av samme type så gi undermappen ett passende navn med `kebab-case`, f.eks. `/buttons`, `/form-elements`)

Hvis ikke det er en component er det mest sannsynlig en feature.
En feature skal alltid i en mappe med `kebab-case`, f.eks. `article-list`. Denne mappen skal inneholde en react-fil med sammenavn som skal være hovedfilen, `ArticleList.tsx` (`camelCase`). Komponenter som kun tilhører denne featuren og ikke gjenbrukes andre steder i koden skal ligger i denne mappen og filnavnet skal være i _camelCase_.

## Hosting av nettsiden
Nettsiden er hostet på Vercel. Vi valgte Vercel ettersom det er lett å bruke og Bekk har en bedriftskonto her. Hvis du oppretter nye prosjektvariabler, er det viktig å legge dem til her.

## Sanity 
- **Teaser side animasjon:** gif som vises på teaser page når den er skrudd på
- **Adminbrukere:** Brukere som har admin-tilgang, altså tilgang til fagdag.bekk.no/admin, kan også brukes under utvikling av ny funksjonalitet som ikke er helt klar for å vises i prod enda.
- **Slug:** autogenereres ved klikk på "generate", brukes som en id på fagdag, særlig når man skal hente arkiverte fagdager
- **Fellesbegivenheter:** (commonActivitites), viser begivenheter som er felles for alle, som frokost, lunsj etc.
- **Blokker med tidspunkt:** (bulk), tidsbolker som har ett eller flere bidrag i seg
- **Kartbilder:** gjør det mulig å ha kartbilder
- **Logo for fagdag:** (conferenceImage), brukes som banner
- **Informasjonsblokker:** en blokk _kan_ ha tittel, beskrivelse, bilde, og vil vises under fagdag.bekk.no/info
- **Musepeker:** her kan man laste opp musepeker for både vanlig og pointer. Hvis musepeker ikke dukker opp, sjekk at du har riktig størrelse, maks 32x32 px.
- **Fargepalett:** fagdag-tema-farger

## Hosting av nettsiden
Nettsiden er hostet på Vercel. Vi valgte Vercel ettersom det er lett å bruke og Bekk har en bedriftskonto her. Hvis du oppretter nye prosjektvariabler, er det viktig å legge dem til her.

## Konsept og Figma

_Legg inn lenke til figma._