# Arkkitehtuuri

## Arkkitehtuurikaavio

```mermaid
graph TD
    subgraph Client
        A[Browser / Application]
    end

    subgraph Frontend
        B[Expo Go + React Native App]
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
    B -- useDispatch / useSelector --> C
    C -- API (GET, POST, PUT, DELETE) --> D
    D -- SQL Queries --> E
```

---

## Frontend

### Teknologiat

- Expo Go  
- React Native  
- TypeScript  
- Redux Toolkit  
- Axios  

### Kansiot

- `components/` – Uudelleenkäytettävät React Native -komponentit  
- `reducers/` – Redux-slicet ja tilanmuutokset  
- `services/` – API-kutsut backendille  
- `store/` – Reduxin store-konfiguraatio  
- `styles/` – Tyylitiedostot  
- `utils/` – Apufunktiot  
- `__tests__/` – Yksikkötestit  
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

- Komponentti- ja integraatiotestaukseen käytetään React Native Testing Librarya ja Jest-testirunkoa.

---

## Backend

### Teknologiat

- Node.js  
- Express  
- Prisma ORM  
- Supertest  

### Kansiot

- `src/` – Sovelluksen juurikansio, sisältää päälogiikan ja käynnistystiedoston  
- `prisma/` – Tietokannan skeemat, migraatiot ja Prisma-konfiguraatio  
- `controllers/` – HTTP-reittien käsittelijät, jotka vastaavat pyyntöihin ja päivittävät tietokantaa  
- `utils/` – Apufunktiot kuten virheenkäsittely, loggerit ja token-generaattorit  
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

    A --> B
    B --> D
    B --> C
    C --> B
    D --> B
```


### Testaus

- Backendin yksikkö- ja integraatiotestaukseen käytetään Supertest-kirjastoa yhdessä Jestin kanssa.
- Testit kattavat reitit, virheenkäsittelyn ja tietokantaintegraation.
