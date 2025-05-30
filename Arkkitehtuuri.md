# Arkkitehtuuri

## Teknologia

- Frontend: Expo Go, ReactNative, TypeScript, Redux ja axios
- Backend: Express, middleware, supertest, prisma
- Tietokanta: PostgreSQL

## Arkkitehtuurikaavio


```mermaid
graph TD
    subgraph Client
        A[Browser/Application]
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
    B --useDispatch + useSelector<--> C
    C --API(GET, POST, PUT, DELETE)<--> D
    D --Query<--> E
```

## Frontend

### Teknologiat

- Expo Go 
- ReactNative
- TypeScript
- Redux
- Axios

### Kansiot
- `components/ -React Native komponentit`
- `reudusers/  -Redux-slicet ja tilan muutokset`
- `services/   -API-kutsut serveriin`
- `store/      -Store-konfiguraatio reduxille`
- `styles/     -Tyylitiedosto`
- `utils/      -Apufunktiot`
- `__tests__/  -Yksikkötestit`
- `assets/     -Kuvat`
- `app/        -Juurikomponenttit`

### Tiedon kulku ja hallinta 

-  Frontend:in tilanhallintaan on käytetty "Redux toolkit"-kirjastoa

```mermaid
graph TD
    subgraph Component
        A[Get state from store]
    end

    subgraph Dispatch
        B[Send data to reducer]
    end

    subgraph Reducer
        C[Update state]
    end

    subgraph Services
        E[Send and recive data from server]
    end

    subgraph Server
        F[Backend]
    end

    subgraph Store
        D[Store state]
    end

    A --> B
    B --> C
    C <--> E
    E <--> F
    C --> D
    D --> A

```

### Testaus

- Yksikkö- ja integraatiotestaamiseen käytettiin React Native Testing-kirjastoa

## Backend

### Teknologiat
- Express 
- Supertest
- Prisma

### Kansiot

- `src/           -Sovelluksen juurikansio, sisältää päälogiikan ja käynnistystiedoston`
- `prisma/        -Tietokannan skeemat, migraatiot ja Prisma-konfiguraatio`
- `controllers/   -Reittien käsittelijät, jotka vastaavat HTTP-pyyntöihin ja päivittävät tietokantaa`
- `utils/         -Apufunktiot, kuten virheenkäsittely, loggerit ja token-generaattorit`
- `tests/         -Backendin yksikkö- ja integraatiotestit`

### Tiedon kulku

```mermaid
graph TD
    subgraph Frontend
        A[Client side]
    end

    subgraph Controllers
        B[Recieves data from client side, updates database and send response to client]
    end

    subgraph Database
        C[PostgreSQL database]
    end

    subgraph Middleware
        D[Handle errors and exeptions]
    end





    A <--> B
    B <--> D
    B <--> C


```

### Testaus

Yksikkö- ja integraatiotestaamiseen käytettiin supertest kirjastoa 