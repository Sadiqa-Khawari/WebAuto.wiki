# Kirjastot
Sovellus käyttää ulkoisia kirjastoja sekä joitakin itse luotuja kirjastoja.

## Ulkoiset kirjastot
Ulkoiset kirjastot ladataan **Node Package Manager**-komennoilla **NPM**-repositoriosta. Sovellus käyttää seuraavia ulkoisia kirjastoja:

Kirjasto | Käyttötarkoitus | Asennuskomento
-- | -- | --
Express | URL-reititys ja sivujen renderöinti | `npm install express`
Express-Handlebars | Sivumalline dynaamisen datan esittämiseen | `npm install express-handlebars`
pg | PostgreSQL-tietokantojen käyttäminen | `npm install pg`
pg-pool | Useiden samanaikaisten tietokantayhteyksien tuki | `npm install pg-pool`

## Omat kirjastot
Tavoitteena on pitää pääohjelma `app.js` mahdollisimman lyhyenä ja helposti luettavana. Web-palvelimen perustoimintihin ja URL-reititykseen kuulumattomat tehtävät on määritelty erillisissä moduuleissa. Ne ilmenevät seuraavasta taulukosta:

Kirjasto | Käyttötarkoitus
-- | --
postgres-tools | Tietokantaan liittyvät operaatiot

## Projektin hakemistorakenne
Projektia varten on luotu seuraava hakemistorakenne:

<img width="305" height="698" alt="image" src="https://github.com/user-attachments/assets/c002158a-1734-4e1b-b0e0-718e650945b0" />

## uurihakemisto
Projektin juurihakemistossa on pääohjelma `app.js` sekä itse tehdyt kirjastot sekä ulkoisten kirjatojen lataamiseen tarvittavat tiedostot. Tiedostojen nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta. 

Tiedosto | Käyttötarkoitus
-- | --
`app.js` | Varsinainen Express-sovellus, projektin pääohjelma
`postges-tools.js` | Moduuli tietokantaoperaatioiden suorittamiseen
`settings.json` | Sovelluksen asetukset
`package.json` | Sovelluksen tiedot ja riippuvuudet
`package-lock.json` | Tarkennetut riippuvuudet
`.gitignore` | Estää node.js:n roskatiedostojen päivitykset etärepositorioon

## Public
Hakemistosta löytyvät alihakemistot sivujen staattisille elementeille, kuten css-tiedostoille, kuville, kuvakkeille ja selainpään javascript-koodille.

## Views
Hakemistossa sijaitsevat handlebars-sivupohjat kullekin sivuston sivulle. Sivupohjissa on sivun `body`-osan elementit. `head`-elementin sisältö on määritelty tiedostossa `main.handlebars` ja se on tallennettu alihakemistoon `layouts`.

## docs
Hakemisto on tarkoitettu sovelluksen dokumenttien säilyttämiseen. Wiki-sivujen kuvat löytyvät alihakemistosta `pictures`.



