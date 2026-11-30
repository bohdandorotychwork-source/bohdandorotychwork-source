# Hi, I'm Bohdan 👋

**Full Stack Developer** · Poznań, Poland · open to remote

5+ years of building B2B SaaS and fintech products end to end: from the PostgreSQL schema and NestJS API to Next.js and React Native clients.

## 🛠 Tech stack

| | |
|---|---|
| **Languages** | TypeScript, JavaScript, SQL |
| **Frontend** | React, Next.js (App Router, SSR), React Native, Redux Toolkit, TanStack Query, Zustand, Tailwind CSS, shadcn/ui, React Hook Form, Zod |
| **Backend** | Node.js, NestJS, Express, REST, GraphQL, WebSockets, BullMQ, JWT / RBAC auth |
| **Data** | PostgreSQL, MongoDB, Redis, Prisma, TypeORM, Supabase |
| **Infrastructure** | Docker, GitHub Actions, AWS (S3, EC2), Vercel |
| **Integrations** | Stripe, subscription billing, payment and crypto-wallet APIs, email/SMS providers |
| **Testing** | Jest, Supertest, Playwright |

## 💼 Projects

### INOX: B2B SaaS for UK property management (2024–2026)

Subscription platform for managing agents, landlords and residents: buildings and units, service charges, maintenance requests, documents and communication.

- Backend as NestJS domain modules (properties, residents, finances, maintenance) with clear boundaries
- - Role-based access for several user types, enforced at the API level
  - - Multi-tenant PostgreSQL data model; heavy reports kept fast with indexing and query optimisation
    - - Background jobs on BullMQ and Redis; subscription billing and notification flows
      - - Next.js web app and React Native mobile app sharing TypeScript/Zod contracts with the backend
       
        - **Stack:** TypeScript · NestJS · PostgreSQL · Prisma · Redis · Next.js · React Native · TanStack Query · Tailwind · shadcn/ui · Docker
       
        - ### Nefentus: crypto payments platform for merchants (2021–2024)
       
        - Platform that lets businesses accept crypto payments and manage them from a merchant dashboard.
       
        - - Payment lifecycle services: invoices, transaction statuses, webhooks and payouts, with idempotency to avoid double-processing
          - - Blockchain and wallet providers integrated behind a single internal API
            - - Merchant dashboard in React/Next.js and a React Native companion app, with real-time status updates over WebSockets
              - - Authentication with 2FA and audit logging for financial operations
               
                - **Stack:** TypeScript · NestJS · Express · PostgreSQL · Redis · React · Next.js · React Native · WebSockets · Docker
               
                - ## 🌍 Languages
               
                - English B2 · Ukrainian native
                - 
