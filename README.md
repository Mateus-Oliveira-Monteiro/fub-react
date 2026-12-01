# 🧰 FUB — Plataforma de "bicos" (front-end React)

Front-end de uma plataforma que conecta **quem precisa de um serviço rápido** (contratante) a **quem quer fazer um bico** (prestador). O contratante anuncia vagas, recebe candidatos e fecha contratos. O prestador se candidata, acompanha os bicos solicitados, recebe notificações e avaliações. Foi um projeto em equipe da **FIEC (2022)**, e este repositório tem 100+ commits colaborativos.

![React](https://img.shields.io/badge/React%2018-20232A?logo=react&logoColor=61DAFB)
![React Router](https://img.shields.io/badge/React%20Router%206-CA4245?logo=reactrouter&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20Google-000000?logo=jsonwebtokens&logoColor=white)

## Funcionalidades

| Para o contratante | Para o prestador |
|---|---|
| Anunciar vaga (`/anunciar`) | Listar vagas e ver detalhes (`/vagas`, `/vagas/mais_info/:id`) |
| Ver candidatos de uma vaga (`/candidatos/:id`) | Candidatar-se (`/candidatar`) |
| Contratar e acompanhar contratos | Ver bicos solicitados (`/bicos_solicitados`) e contratos (`/contratado`) |
| Avaliar o prestador (`/avaliacao`) | Cupons de desconto (`/cupom/:id`) |
| Notificações (`/notificacoes`) | Perfil e edição de perfil (`/perfil`) |

O login aceita e-mail e senha ou **conta Google**. O token JWT é decodificado no cliente (`jwt-decode`) e o usuário fica em um **Context** global.

## Arquitetura

```mermaid
flowchart LR
    subgraph Front["FUB React (este repositório)"]
        R[React Router<br/>páginas em src/Pages] --> C[Componentes<br/>VacancyItem · ContractItem<br/>CouponItem · NotificationItem]
        R --> UC[(UserContext<br/>+ useReloadLogin)]
        R --> AX[axios<br/>baseURL /v1/fub]
    end
    AX -- "REST + JWT" --> API[("API FUB<br/>/auth · /user · /contract<br/>/coupon · /notification")]
```

```mermaid
sequenceDiagram
    actor C as Contratante
    actor P as Prestador
    participant F as FUB (front)
    participant A as API
    C->>F: anuncia vaga
    F->>A: POST vaga
    P->>F: candidata-se
    F->>A: POST candidatura
    A-->>C: notificação
    C->>F: escolhe candidato
    F->>A: cria contrato
    A-->>P: notificação "contratado"
    C->>F: avalia o serviço
```

## Estrutura

```
src/
├── Pages/        # uma pasta por tela (Home, Vagas, Anunciar, Candidatos, Contratado, Cupom, Perfil…)
├── Components/   # cards reutilizáveis (vaga, contrato, cupom, notificação, candidato)
├── Contexts/     # UserContext (usuário logado)
├── Hooks/        # useReloadLogin (reidrata a sessão a partir do token)
├── Services/     # instâncias do axios (baseURL da API)
└── Assets/       # imagens
```

## Como executar

```bash
npm install
npm start          # http://localhost:3000
```

> A API original ficava hospedada no Heroku, que não está mais disponível. As telas abrem, mas as chamadas à API precisam de um back-end rodando no endereço configurado em `baseURL` nos arquivos de `src/Services/`.

## Equipe

[Mateus Monteiro](https://github.com/Mateus-Oliveira-Monteiro) · Leonardo · Vinicius Simizu · Vinicius Bortolotti
