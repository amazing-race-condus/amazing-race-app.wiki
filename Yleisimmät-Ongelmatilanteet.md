# Yleisimmät ongelmatilanteet

Täälä on listattus yleisimmät ongelmat, jos ohjelma ei toimi

## Kirjastojen päivitys

- Päivitä backendin ja frontendin kirjastot komennolla `npm install`

## Tietokanta skeema

- Tarkista, että uusin tietokanta skeema on alustettu
- Voit alustaa sen backendissä komenolla `npx prisma generate`

## Eviroment-muuttujat

- Tarkista, että frontend-hakemistossa `.env`-tiedostossa on määritelty muuttujat `EXPO_PUBLIC_BACKEND_URL` ja `EXPO_PUBLIC_WEB_BACKEND_URL`

- Tarkista, että backend-hakemistossa tiedostoissa `.env`, `.env.dev` ja `.env.test` on määritelty muuttujat `DATABASE_URL`, jossa on kullkkin tiedostolle on määritelty joko testi-tietokanta, devaus-tietokanta tai käyttö-tietokanta

