# Arkkitehtuuri

## Arkkitehtuurikaavio

```mermaid
graph TD
    subgraph Client
        A[Browser / Application]
    end

    subgraph Frontend
        B[Expo + React Native App]
    end

    subgraph Redux
        C[Redux Toolkit + Store]
    end

    subgraph Backend
        D[Node.js + Express API]
    end

    subgraph Database
        E[(PostgreSQL)]
    end

    A <--> B
    B -- useDispatch / useSelector <--> C
    C -- API (GET, POST, PUT, DELETE) <--> D
    D -- SQL Queries <--> E
```

---

## Frontend

### Teknologiat

- Expo
- React Native  
- TypeScript
- Redux Toolkit  

### Hakemistot
- `assets/` – Kuvat ja videot
- `src` – Sovelluksen juurikansio, sisältää päälogiikan ja käynnistystiedoston
  - `components/` – React Native -komponentit
  - `reducers/` – Redux-slicet ja tilanmuutokset  
  - `services/` – API-kutsut backendille  
  - `store/` – Reduxin store-konfiguraatio  
  - `styles/` – Tyylitiedostot  
  - `utils/` – Apufunktiot    
  - `assets/` – Kuvakkeet, kuvat ja muut resurssit  
  - `app/` – Sovelluksen juurikomponentit ja navigaatio 

### Tiedon kulku ja tilanhallinta

Redux Toolkit hallinnoi frontendin tilaa seuraavan tiedonkulun mukaisesti:

```mermaid
graph TD
    subgraph Component
        A[Komponentti hakee tilan Storesta]
    end

    subgraph Dispatch
        B[Dispatch kutsuu Reduceria]
    end

    subgraph Reducer
        C[Päivittää tilan Storeen]
    end

    subgraph Services
        E[Käsittelee API-kutsut backendille]
    end

    subgraph Server
        F[Express Backend]
    end

    subgraph Store
        D[Redux Store]
    end

    A --> B
    B --> C
    C --> D
    D --> A
    C <--> E
    E <--> F
```

### Testaus

- Sovelluksen komponentti- ja integraatiotestauksessa käytetään React Native Testing Librarya yhdessä Jest-testirungon kanssa. Testit sijoitetaan samaan hakemistoon kuin testattavat komponentit tai moduulit, mikä helpottaa testien ylläpitoa ja parantaa koodin luettavuutta. Tilanhallinnan mokkaukseen hyödynnetään @reduxjs/toolkit-kirjaston storea, jonka avulla voidaan simuloida sovelluksen tilaa ilman oikeaa backend-yhteyttä. Testit kattavat sekä yksittäisten komponenttien toiminnallisuuden että laajempia käyttäjäpolkuja integraatiotestien muodossa.
---

## Backend

### Teknologiat

- Node.js  
- Express  
- Prisma ORM
- TypeScript

### Kansiot

- `src/` – Sovelluksen juurikansio, sisältää päälogiikan ja käynnistystiedoston
   - `controllers/` – Sovelluksen logiikka: käsittelee liiketoimintasäännöt, hakee ja päivittää tietoa tietokannassa
   - `routes/` –  HTTP-reittien määrittely ja pyyntöjen ohjaus oikeille controllereille
   - `utils/` – Apufunktiot kuten virheenkäsittely ja syötteen validointi
   - `services/` - Monimutkaisemmat apufunktiot ja liiketoimintalogiikka, kuten algoritmit
- `prisma/` – Tietokannan skeemat, migraatiot ja Prisma-konfiguraatio
- `tests/` – Yksikkö- ja integraatiotestit

### Tiedon kulku

```mermaid
graph TD
    subgraph Frontend
        A[Käyttäjäpuoli]
    end

    subgraph Controllers
        B[Reitit ja logiikka: vastaanottaa, käsittelee ja vastaa]
    end

    subgraph Middleware
        D[Virheiden ja autentikoinnin käsittely]
    end

    subgraph Database
        C[PostgreSQL]
    end

    A <--> B
    B --> D
    B --> C
    C --> B
    D --> B
```

### Testaus

- Backendin yksikkö- ja integraatiotestaukseen käytetään Supertest-kirjastoa yhdessä Jestin kanssa.
- Testit on sijoitettu erilliseen hakemistoon backendin juuressa.
- Testit kattavat reitit, virheenkäsittelyn ja tietokantaintegraation.
