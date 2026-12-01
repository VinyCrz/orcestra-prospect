<div align="center">

<img src="brand/logo-orcestra.png" alt="Orc'estra Prospect" width="260" />

### Prospecting Brazilian Junior Enterprises, from the map to the first contact

**English** · [Português](README.md)

B2B prospecting platform built for **Orc'estra Gamificação**, focused on Brazil's *Empresas Juniores*
(Junior Enterprises: student-run consulting firms inside universities). It combines a national database of
Junior Enterprises, built from public data only, with a sales pipeline that is simple to use.

[![CI](https://github.com/VinyCrz/orcestra-prospect/actions/workflows/ci.yml/badge.svg)](https://github.com/VinyCrz/orcestra-prospect/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io)
[![LGPD](https://img.shields.io/badge/LGPD-institutional%20data-014E18)](docs/base-ejs.md)

[Features](#-what-it-does) · [Screens](#%EF%B8%8F-screens) · [The database](#%EF%B8%8F-the-junior-enterprise-database) ·
[How it works](#%EF%B8%8F-how-it-works) · [Run locally](#-run-locally) · [Documentation](#-documentation)

<br />

<img src="docs/imagens/lista-ejs.jpg" alt="List of Junior Enterprises with score, status and a Prospect button" width="820" />

<sub>The interface is in Portuguese, since the product is used by a Brazilian sales team.</sub>

</div>

---

## 💡 Why it exists

Prospecting Junior Enterprises was hard work: the information is spread across the Brasil Júnior website,
27 state federations, universities and social media, and tracking who had already been contacted ended up in
spreadsheets.

**Orc'estra Prospect** brings everything into one place. It shows which Junior Enterprises exist, how to reach
each one and which are most worth pursuing, and the team follows every conversation until it becomes a meeting.

<table>
  <tr>
    <td align="center"><h2>1,515</h2>Junior Enterprises mapped</td>
    <td align="center"><h2>27/27</h2>states covered</td>
    <td align="center"><h2>1,048</h2>with a public contact channel</td>
    <td align="center"><h2>0</h2>made-up data points</td>
  </tr>
</table>

## ✨ What it does

| Feature | Purpose |
| --- | --- |
| 🗺️ **National database** | Name, university, city, federation, company registration number (CNPJ) and institutional channels (website, Instagram, LinkedIn, e-mail, WhatsApp), each with its source. |
| 🔎 **Filters that make sense** | By contact channel ("e-mail only", "has website and LinkedIn"), region, state, federation, status, ICP tier, area and more. Filters live in the URL, so views can be shared. |
| 🎯 **One-click prospecting** | The **Prospect** button adds the organization to your portfolio and to the pipeline. If it goes back to "Not worked", it is free for someone else. |
| 📊 **Kanban pipeline** | Drag organizations between stages: first contact, conversation, meeting, opportunity, lost or nurturing. |
| 🧮 **ICP score** | A 0–100 score and an A–D tier show which organizations to prioritize. Weights are configurable. |
| 💬 **Cadences and templates** | Message sequences with tasks on the agenda. The system drafts the text and opens WhatsApp or e-mail, but **nothing is sent automatically**. |
| 🏆 **Gamified dashboard** | Team goals, ranking, achievements, response rate per channel and coverage per federation. |
| 🔐 **LGPD and auditing** | Opt-out, suppression list, contact export and anonymization, and a log of every relevant action (LGPD is Brazil's data protection law). |

## 🖼️ Screens

<table>
  <tr>
    <td width="50%"><img src="docs/imagens/detalhe-ej.jpg" alt="Junior Enterprise detail page" /></td>
    <td width="50%"><img src="docs/imagens/filtros-escuro.jpg" alt="Filter panel in dark theme" /></td>
  </tr>
  <tr>
    <td align="center"><b>Organization page</b>: details, channels and pipeline actions</td>
    <td align="center"><b>Filters</b> grouped in sections, shown in dark theme</td>
  </tr>
</table>

The layout is responsive, with light and dark themes in the Orc'estra brand colors.

## 🗂️ The Junior Enterprise database

The database is built by a custom collector (`scripts/coleta`) that **uses public sources only**:

- the national Junior Enterprise registry published by FEJERS, plus federation and university pages;
- **Receita Federal** (Brazil's federal tax registry: CNPJ and registration status) and **IBGE** (municipalities and regions);
- automatic checks of each organization's website, from which e-mail and WhatsApp **published by the organization itself** are taken;
- social media profiles confirmed by search, each with a link to the evidence.

Rules that never change: **nothing is made up** (a field without a source stays empty), only **institutional data**
is stored, and organizations without any contact channel are hidden, not deleted. Details in
[`docs/base-ejs.md`](docs/base-ejs.md); current numbers in [`data/RELATORIO.md`](data/RELATORIO.md) (both in Portuguese).

## ⚙️ How it works

```mermaid
flowchart TB
  F["Public sources"] --> C["Collector"]
  C --> DB[("PostgreSQL")]
  U(["Sales team"]) --> W["Next.js front end"]
  W -->|"/api/*"| A["NestJS API"]
  A --> DB
  A --> R[("Redis + queues")]
```

- **pnpm monorepo** with four packages: the front end (`apps/web`), the API (`apps/api`), shared code
  (`packages/shared`) and the collector (`scripts/coleta`).
- Front end and API **validate with the same Zod schemas**, so each rule changes in one place only.
- The browser only talks to the front end, which forwards `/api/*` to the API. There is no CORS, and the session
  cookie is `httpOnly`.
- Passwords use argon2id, access tokens last 15 minutes with a rotating refresh token, there is rate limiting and
  three roles (ADMIN, GESTOR and SDR).
- **Continuous integration** on GitHub Actions runs lint, tests and the build of every package on each push.

| Layer | Technologies |
| --- | --- |
| Front end | Next.js 15 (App Router), Tailwind CSS 4, shadcn/ui, TanStack Query and Table, React Hook Form |
| API | NestJS 11, Prisma 6, PostgreSQL 16, Redis 7 + BullMQ, Swagger |
| Tests | Vitest, Jest (over 150 API tests), Playwright (E2E) |
| Deploy | Render (front end and API in a single service) and Neon (Postgres) |

## 🚀 Run locally

Requires Node 20+, pnpm 9 and Docker.

```bash
git clone https://github.com/VinyCrz/orcestra-prospect.git
cd orcestra-prospect
cp .env.example .env              # set JWT_ACCESS_SECRET and ADMIN_SENHA
pnpm install
docker compose up -d postgres redis
pnpm db:migrate && pnpm db:seed   # creates the ADMIN user and loads the database
pnpm dev                          # web at http://localhost:3000 · API at :3001 (Swagger at /docs)
```

To run everything in Docker, see the environment variables or run the tests, check the
[technical guide](docs/guia-tecnico.md).

## 📚 Documentation

The detailed documentation is written in Portuguese.

| Document | Contents |
| --- | --- |
| [Technical guide](docs/guia-tecnico.md) | scripts, authentication, variables, roles, LGPD, backup, tests and design |
| [Commands](docs/comandos.md) | every command (Docker, database, tests, E2E) |
| [Architecture](docs/arquitetura.md) | auth, proxy, database and technical decisions |
| [Junior Enterprise database](docs/base-ejs.md) | collector, sources, website checks and LGPD for the data |
| [Decisions](docs/decisoes.md) | product decisions made at each stage |
| [Deploy](docs/deploy.md) | how to publish for free on Render and Neon |
| [Palette](brand/paleta.md) | brand colors and logo |

<div align="center">
<br />
<sub>Built for <b>Orc'estra Gamificação</b> · internal use · public and institutional data, handled under the LGPD</sub>
</div>
