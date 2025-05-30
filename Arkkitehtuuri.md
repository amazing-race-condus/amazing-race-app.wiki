# Arkkitehtuuri

## Teknologia

- Frontend: Expo Go, ReactNative, TypeScript, Redux ja axios
- Backend: Express, middleware, supertest, prisma
- Tietokanta: PostgreSQL

## Arkkitehtuurikaavio


```mermaid
graph TD
    subgraph Client
        A[User Browser]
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
    B <--> C
    B --API(GET, POST, PUT, DELETE)<--> D
    D --Query<--> E
```

## Frontend

- Kansiot: components/, reudusers/, services/, store/, styles/, utils/
- Tilan hallinta: Redux Toolkit
- Tiedon kulku: Komponentti -> dispatch -> reducer -> store -> komponentti

## Backend

