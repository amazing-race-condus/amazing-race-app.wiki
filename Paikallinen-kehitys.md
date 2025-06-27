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

- Lisää jokaiseen .env-tiedostoon oikeat muuttujat ja salaisuudet. Huomaa, että tietokannat kannattaa olla erit (tuotantotietokanta, kehitystietokanta ja testitietokanta):

```
DATABASE_URL=postgresql://<käyttäjä>:<salasana>@<host>:<port>/<tietokanta>
SECRET=<salainen JWT-token.>
EMAIL=<palautus sähköposti>
EMAILPW=<palautus sähköpostin salasana / kirjautumis-token>
FROTNEND_URL=<URL, missä frontend on käynnissä. (käytetään resetpassword toiminnossa)>
```

- Generoi Prisma-skeema komennolla:

  ```
  npx prisma generate
  ```
## Tietokannan resetointi

- Siirry backend-kansioon
  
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
  EXPO_PUBLIC_BACKEND_URL=http://<ngrok-url>/api
  ```

  ```
  EXPO_PUBLIC_WEB_BACKEND_URL=http://localhost:3000/api
  ```

  ```
  EXPO_PUBLIC_SOCKET_URL_WEB=http://localhost:3000
  ```

  ```
  EXPO_PUBLIC_SOCKET_URL_MOBILE=http://<ngrok-url>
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
- Sovelluksen voi myös käynnistää manuaalisesti ajamalla seuraavat komennot:
1. 
```
ngrok http 3000
```
2. Backend-kansiossa
```
npm run dev
```
3. Frontend-kansiossa
```
npx expo start --tunnel
```
- Skannaa terminaalissa näkyvä QR-koodi **Expo Go** -sovelluksella puhelimessasi.

## Muutokset tietokantaskeemaan

- Kun tietokantaskeemaan tehdään muutoksia, pitää tietokannan migraatio suorittaa backend-kansiossa seuraavilla komennoilla:
```
npm run migrate:dev
npm run migrate:test
npx prisma migrate dev
npx prisma generate
```

## Vaihtoehtoinen käynnistystapa
Kehityksen voi myös vaihtoehtoisesti saada toimimaan kun tietokoneen ja puhelimen langallisesti ja varmistaa, että ne ovat samassa verkossa. Android-puhelimella täytyy asetuksista laitaa päällee "USB-debugging"-asetus ja tietokoneelle täytyy asentaa Googlen ADB (android debug bridge). Näin sovelluksen voi saada toimimaan ilman ngrok. Nyt frontendin .env voi vaihtaa localhost ja <ngrok> kohdat expon antamalla `ext://` alkuisella ip-osoitteella, mutta ilman `ext://` kohtaa.

## Testaus

Anna seuraavat komennot `frontend/`- tai `backend/`-hakemistossa.

### Testit

- Suorita testit:

```
npm test
```

### Testikattavuus

- Generoi kattavuusraportti:
```
npm test -- --coverage
```
- Avaa selaimessa raportti, joka on hakemistossa `frontend/coverage/lcov-report/index.html` tai `backend/coverage/lcov-report/index.html`.

### Koodin tyylitarkastus

- Suorita koodin tyylitarkastus:
```
npm run lint
```