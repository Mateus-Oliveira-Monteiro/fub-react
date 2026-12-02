# 🧰 FUB — Gig-work platform (React front end)

Front end of a platform that connects **people who need a quick job done** (clients) with **people looking for gig work** (workers). Clients post job openings, receive applicants and close contracts. Workers apply, track the gigs they requested and receive notifications and ratings. It was a team project at **FIEC (2022)**, and this repository has 100+ collaborative commits.

![React](https://img.shields.io/badge/React%2018-20232A?logo=react&logoColor=61DAFB)
![React Router](https://img.shields.io/badge/React%20Router%206-CA4245?logo=reactrouter&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20Google-000000?logo=jsonwebtokens&logoColor=white)

## Features

| For clients | For workers |
|---|---|
| Post a job opening (`/anunciar`) | Browse openings and see details (`/vagas`, `/vagas/mais_info/:id`) |
| See an opening's applicants (`/candidatos/:id`) | Apply (`/candidatar`) |
| Hire and track contracts | See requested gigs (`/bicos_solicitados`) and contracts (`/contratado`) |
| Rate the worker (`/avaliacao`) | Discount coupons (`/cupom/:id`) |
| Notifications (`/notificacoes`) | Profile and profile editing (`/perfil`) |

Login accepts email and password or a **Google account**. The JWT is decoded on the client (`jwt-decode`) and the user is stored in a global **Context**.

## Architecture

```mermaid
flowchart LR
    subgraph Front["FUB React (this repository)"]
        R[React Router<br/>pages in src/Pages] --> C[Components<br/>VacancyItem · ContractItem<br/>CouponItem · NotificationItem]
        R --> UC[(UserContext<br/>+ useReloadLogin)]
        R --> AX[axios<br/>baseURL /v1/fub]
    end
    AX -- "REST + JWT" --> API[("FUB API<br/>/auth · /user · /contract<br/>/coupon · /notification")]
```

```mermaid
sequenceDiagram
    actor C as Client
    actor P as Worker
    participant F as FUB (front)
    participant A as API
    C->>F: posts an opening
    F->>A: POST opening
    P->>F: applies
    F->>A: POST application
    A-->>C: notification
    C->>F: picks an applicant
    F->>A: creates contract
    A-->>P: "hired" notification
    C->>F: rates the service
```

## Structure

```
src/
├── Pages/        # one folder per screen (Home, Vagas, Anunciar, Candidatos, Contratado, Cupom, Perfil…)
├── Components/   # reusable cards (opening, contract, coupon, notification, applicant)
├── Contexts/     # UserContext (logged-in user)
├── Hooks/        # useReloadLogin (restores the session from the token)
├── Services/     # axios instances (API baseURL)
└── Assets/       # images
```

## How to run

```bash
npm install
npm start          # http://localhost:3000
```

> **Project status: offline.** The original API was hosted on Heroku and is no longer available, and the front end is not deployed anywhere. The screens load locally, but API calls need a back end running at the address set in `baseURL` in the files under `src/Services/`.

## Team

[Mateus Monteiro](https://github.com/Mateus-Oliveira-Monteiro) · Leonardo · Vinicius Simizu · Vinicius Bortolotti
