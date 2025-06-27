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
    D -- WebSockets / socket.io <--> C
```

---

## Frontend

### Teknologiat

- Expo
- React Native
- Redux Toolkit  
- Socket.io

### Hakemistot
- `assets/` – Kuvat ja videot
- `src` – Sovelluksen juurikansio, sisältää päälogiikan ja käynnistystiedoston
  - `components/` – React Native -komponentit
  - `reducers/` – Redux-slicet ja tilanmuutokset  
  - `services/` – API-kutsut backendille  
  - `store/` – Reduxin store-konfiguraatio  
  - `styles/` – Tyylitiedostot  
  - `utils/` – Apufunktiot
  - `websocket/` – Websocket liittyvät funktiot ja konfiguraatiot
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

Sovelluksessa käytetään React Native Testing Librarya komponentti- ja integraatiotestaukseen sekä Jest-testirunkoa testien suorittamiseen.

* Testit sijoitetaan samaan hakemistoon kuin testattavat komponentit tai moduulit, jolloin testit pysyvät lähellä niiden kohteita ja ylläpito on helpompaa.
* Tilanhallinnan mokkaukseen hyödynnetään @reduxjs/toolkit-kirjaston storea, joka mahdollistaa testien ajamisen ilman oikeaa backend-yhteyttä tai tuotantotilaa.
* Testit kattavat sekä yksittäisten komponenttien toiminnan että laajempia käyttäjäpolkuja integraatiotestien muodossa.
---

## Backend

### Teknologiat

- Node.js  
- Express  
- Prisma ORM
- Socket.io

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

Backendin yksikkö- ja integraatiotestauksessa käytetään Supertest-kirjasto testaamiseen yhdessä Jest-testirungon kanssa. 
* Testit on sijoitettu erilliseen tests/-hakemistoon backendin juuressa, mikä pitää testikoodin erillään tuotantokoodista ja selkeyttää projektin rakennetta. 
* Testit kattavat keskeiset osa-alueet, kuten reitit, virheenkäsittelyn ja tietokantaintegraation, varmistaen sovelluksen vakauden ja luotettavuuden eri tilanteissa.
