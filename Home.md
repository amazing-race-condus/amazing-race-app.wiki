## Kielet

- Koodi kokonaan englanniksi
- Dokumentaatio suomeksi

## Teknologiat

- Frontendissä React Native
- Backend node.js / javascript / Typescript
- Tietokantana PSQL

## Branching & Git -käytännöt

- Commit-viestit englanniksi. Viestit käskymuodossa ja isolla alkukirjaimella.
- Squashataan pienemmät commitit isommiksi kokonaisuuksiksi.
- Jokaiselle featurelle oma branch
- Pyritään pitämään branchit mahdollisimman lyhytaikaisina
- Tarvittaessa branchit voi jakaa pienempiin osiin
- Branchin nimeen sisällytetään branchin tyyppi (esim. UI, Fix)
- Main branch aina toimiva

## Definition of Done

- Hyväksymiskriteerit täyttyvät
- Koodi noudattaa sovittua tyyliä
- Story on testattu
- Story on vertaisarvioitu (joku muu on tarkistanut koodin)
- Asiakas hyväksyy storyn

## Paikallinen kehitys

### Projektin alustaminen

- Kloonaa repositorio komennolla ```git clone git@github.com:amazing-race-condus/amazing-race-app.git```

#### Backendin alustaminen

- Siirry backend hakemistoon ja alusta backend komennolla ```npm install```

#### Tietokannan alustaminen

- Luo backendiin tiedosto .env
- Lisää sinne muuttuja ```DATABASE_URL```, jonka arvoksi pistät oman psql-tietokannan
- Alusta tietokanta ajamalla backendissä komento ```npx prisma generate```

#### Fronendin alustaminen

- Siirry frontend hakemistoon ja alusta se komennolla ```npm install```
- Luo frontendiin tiedosto .env

#### Ngrok asennus

- Asenna koneelle ngrok esimerkiksi ubuntulla komennolla ```sudo snap install ngrok```
- Luo ngrok käyttäjä osoitteessa https://ngrok.com/ 
- Lisää laitteelle luodun käyttäjän ngrok autentikaatio token esimerkiksi ubuntulla komennolla ``` ngrok config add-authtoken TOKEN```, missä TOKEN löytyy osoitteesta https://dashboard.ngrok.com/get-started/your-authtoken 

#### Expo Go:n asennus

- Asenna Expo Go-sovellus puhelimeen

#### Sovelluksen käynistys

- Käynistä sovellus ajamalla komento ```bash dev-run.sh``` juurihakemistossa
- Käynistä sovellus Expo Go:n avulla skannaamalla terminaalissa olevan QR-koodin   


