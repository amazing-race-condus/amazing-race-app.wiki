# Yleisimmät ongelmatilanteet

Tässä on listattu yleisimmät ongelmat, joita voi esiintyä, jos ohjelma ei toimi odotetusti.

## Kirjastojen päivitys

- Varmista, että kaikki riippuvuudet on asennettu sekä frontendissä että backendissä komennolla:

  ```
  npm install
  ```

## Tietokannan skeema

- Tarkista, että käytössä on uusin tietokantamalli.
- Voit generoida ja alustaa skeeman backendissä komennolla:

  ```
  npx prisma generate
  ```

## Ympäristömuuttujat

### Frontend

- Varmista, että frontendin juurihakemistossa sijaitsevassa `.env`-tiedostossa on määritelty seuraavat muuttujat:

  ```
  EXPO_PUBLIC_BACKEND_URL=
  ```
  ```
  EXPO_PUBLIC_WEB_BACKEND_URL=
  ```

### Backend

- Tarkista, että backendin hakemistossa on määritelty seuraavat ympäristömuuttujat tiedostoissa `.env`, `.env.dev` ja `.env.test`:

  ```
  DATABASE_URL=
  ```

- Jokaisessa tiedostossa `DATABASE_URL`-muuttujan tulee osoittaa oikeaan tietokantaan:
  - `.env` → tuotantotietokanta
  - `.env.dev` → kehitystietokanta
  - `.env.test` → testitietokanta

