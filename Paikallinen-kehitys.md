# Paikallinen kehitys

## Projektin alustaminen

- Kloonaa repositorio komennolla:

  ```
  git clone git@github.com:amazing-race-condus/amazing-race-app.git
  ```

## Backendin alustaminen

- Siirry `backend/`-hakemistoon:

  ```
  cd backend
  ```

- Asenna riippuvuudet:

  ```
  npm install
  ```

## Tietokannan alustaminen

- Luo `backend/`-hakemistoon seuraavat tiedostot:
  - `.env`
  - `.env.dev`
  - `.env.test`

- Lisää jokaiseen tiedostoon `DATABASE_URL`-muuttuja, joka osoittaa oikeaan tietokantaan (tuotantotietokanta, kehitystietokanta ja testitietokanta):

  ```
  DATABASE_URL=postgresql://<käyttäjä>:<salasana>@<host>:<port>/<tietokanta>
  ```

- Generoi Prisma-skeema komennolla:

  ```
  npx prisma generate
  ```
## Tietokannan resetointi

- Siirry backend -kansioon
  
  ```
  cd backend
  ```

- Resetoi tietokanta

  ```
  npm run reset:dev
  ```

- Lisää tietokantaan rastit, ryhmät ja etäisyydet

  ```
  npm run seed:dev
  ```

## Frontendin alustaminen

- Siirry `frontend/`-hakemistoon:

  ```
  cd frontend
  ```

- Asenna riippuvuudet:

  ```
  npm install
  ```

- Luo `.env`-tiedosto ja määritä seuraavat muuttujat:

  ```
  EXPO_PUBLIC_BACKEND_URL=http://<ngrok-url>
  ```
  ```
  EXPO_PUBLIC_WEB_BACKEND_URL=http://localhost:3000/api
  ```

## Ngrokin asennus

- Asenna ngrok (esimerkiksi Ubuntussa):

  ```
  sudo snap install ngrok
  ```

- Luo käyttäjä osoitteessa:  
  https://ngrok.com/

- Lisää autentikaatiotoken koneelle:

  ```
  ngrok config add-authtoken <TOKEN>
  ```

  Token löytyy osoitteesta:  
  https://dashboard.ngrok.com/get-started/your-authtoken

## Expo Go -sovellus

- Asenna **Expo Go** -sovellus puhelimeesi (Android/iOS).

## Sovelluksen käynnistys

- Siirry projektin juurihakemistoon ja käynnistä sovellus komennolla:

  ```
  bash dev-run.sh
  ```

- Skannaa terminaalissa näkyvä QR-koodi **Expo Go** -sovelluksella puhelimessasi.

## Muutokset tietokantaskeemaan

- Kun tietokantaskeemaan tehdään muutoksia, pitää tietokannan migraatio suorittaa backend kansiossa seuraavilla komennoilla:
```
npm run migrate:dev
npm run migrate:test
npx prisma migrate dev
npx prisma generate
```

## Testaus

### Testit

- Suorita testit `frontend/`- tai `backend/`-hakemistossa:

```
npm test
```

### Testikattavuus

- Generoi kattavuusraportti `backend/`-hakemistossa:
```
npm test -- --coverage
```
- Avaa tiedostossa `backend/coverage/lcov-report/index.html` oleva raportti selaimessa.

### Koodin tyylitarkastus

- Suorita koodin tyylitarkastus `frontend/`- tai `backend/`-hakemistossa:
```
npm run lint
```