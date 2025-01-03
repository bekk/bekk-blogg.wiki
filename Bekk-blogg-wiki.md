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
- **Styling, Tailwind**: For styling bruker vi Tailwind CSS-rammeverket, som muliggjør rask og effektiv styling direkte i komponentene gjennom inline-styling.
-  **Linting og Kodeformattering**: ESLint benyttes til linting og Prettier til kodeformattering for å opprettholde høy kodekvalitet og konsistens.
- **Plausible**: Brukes til målinger 
- **Algolia**: Brukes til søk og anbefaling av relatert innhold.
- **Brevo**: Brukes til å sende ut nyhetsbrev.

## Kode og struktur

Vi har laget en monolittisk applikasjon, hvor både CMS og frontend er plassert i samme mappe <3 

Før du starter applikasjonen, må du hente miljøvariabler fra 1password. Start applikasjonen og gå til [localhost:5137](http://localhost:5137/) for å se den lokale versjonen av nettsiden, og til [localhost:3333](http://localhost:3333) for å se den lokale versjonen av Sanity Studio. Du trenger tilgang til Sanity for å kjøre opp Sanity på prosjektet. Har du ikke tilgang spør noen på teamet! 

### Struktur i prosjektet
Nedenfor ser du den delen av kodestrukturen du kommer til å forholde deg mest til. Kodebasen er satt opp med _feature-based mappestruktur_. 

`/web` er mappen som inneholder hele applikasjonen mens `/sanity` inneholder alt Sanity-relatert og /tts inneholder et Next.js-basert API som brukes fordi Remix ikke støtter deploy til Vercel Edge Functions. Kun API-relatert kode skal legges her.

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
|
├── /tts
│   ├── /app
│   │   ├── /tts
│   │   ├── layout
│   │   ├── page.tsx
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
Når du lager en komponent burde du spørre deg selv "kommer denne komponenten til å brukes flere steder og er den relativt liten og ukompleks?". Hvis er og gjør det skal den i components. Alle komponentnavn skal være i _camelCase_. (Er det behov for å lage undermapper for å gruppere flere komponenter av samme type så gi undermappen ett passende navn med _kebab-case_, f.eks. `/buttons`, `/form-elements`)

Hvis ikke det er en component er det mest sannsynlig en feature.
En feature skal alltid i en mappe med _kebab-case_, f.eks. `/article-list`. Denne mappen skal inneholde en react-fil med samme navn, f.eks. `ArticleList.tsx` (_camelCase_). Dette kommer til å være hovedfilen i mappen. Komponenter som kun tilhører denne featuren og ikke skal gjenbrukes andre steder i applikasjonen skal ligge i denne mappen og filnavnet skal være i _camelCase_.

## Hosting av nettsiden
Nettsiden er hostet på Vercel. Vi valgte Vercel ettersom det er lett å bruke og Bekk har en bedriftskonto her. Hvis du oppretter nye prosjektvariabler, er det viktig å legge dem til her.

## Sanity 
- **Alle innlegg**
-- Her finner du alle innlegg som er skrevet.
- **Forfattere:**
-- Her finner du alle forfattere.
- **Kategorier:**
-- Her finner du alle kategorier som skal være på norsk så langt det er mulig.

## Konsept og Figma

[Figma](https://www.figma.com/files/1035322004213262215/project/288187421)

## Algolia
[Algolia](https://www.figma.com/files/1035322004213262215/project/288187421) brukes til søk og anbefaling av relatert innhold. Hver gang en endring utføres og publiseres i sanity, fyres et webhook av, slik at innholdet i algolia er syncet med sanity. Kun de viktigste delene av innlegget er i algolia:
- objectID
- title
- authors
- tags
- availableFrom
- type
- coverImage
- summary
- wordCount
- slug
- availableFromMillis

Etter første gangen algolia er indeksert, vil alle endringer bli automatisk syncet i algolia. Har man behov for å indeksere alt på nytt kan dette gjøres med kodeforslaget under.

<details>
<summary>Indeksere algolia + sanity første gang</summary>

````
import sanityServerClient from '$lib/utils/sanityServerClient'
import algoliasearch from 'algoliasearch'

export const algoliaInstance = algoliasearch(
  process.env['ALGOLIA_APPLICATION_ID'],
  process.env['ALGOLIA_ADMIN_KEY'],
)

const QUERY = `YOUR_QUERY_HERE`

export const get = async (request) => {
  // Basic security to prevent others from hitting this API
  const passphrase = request.query.get('passphrase')
  if (passphrase !== process.env['ALGOLIA_SECRET']) {
    return {
      status: 401,
    }
  }

  const documents = await sanityServerClient.fetch(QUERY)

  const index = algoliaInstance.initIndex(process.env['ALGOLIA_INDEX'])

  try {
    console.time(`Saving ${documents.length} documents to index:`)
    await index.saveObjects(documents)
    console.timeEnd(`Saving ${documents.length} documents to index:`)
    return {
      status: 200,
      body: 'Success!',
    }
  } catch (error) {
    console.error(error)
    return {
      status: 500,
      body: error,
    }
  }
}

````
Kilde: https://hdoro.dev/integrating-sanity-io-algolia

</details>

## Brevo
