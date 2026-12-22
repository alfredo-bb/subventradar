# SubventRadar

**Grant and public-tender alerts for accounting and advisory firms, classified per client by an LLM and delivered every morning by email or straight into Claude Desktop through MCP.**

🔗 **[subventradar.com](https://subventradar.com)**

> This is a commercial product, so the source code is private. This repository documents what it does and how it is built. I'm happy to walk through the code in an interview.

<!-- TODO: screenshot or GIF of the daily email and a query in Claude Desktop -->
![Daily email](docs/email.png)

## The problem

Spanish *gestorías* (accounting and advisory firms) look for grants on behalf of dozens of small-business clients. More than 50,000 calls are published every year across national, regional and EU sources. Many are first come, first served, so finding them two days late means the client is out. Checking them by hand takes hours, and a missed deadline is lost money for the client.

## What it does

- **Onboards each client from its tax ID (CIF):** sector, legal form and region are pulled from the Companies Register automatically.
- **Monitors 19 official sources every day:** BOE, BDNS, CDTI, Red.es, ENISA, regional gazettes (BOA, DOGC, BOJA, BOCM, BOPV…) and Horizon Europe.
- **Matches every new call against every client profile** and decides whether it is relevant.
- **Flags first-come, first-served calls**, where arriving early is what wins the money.
- **Sends each advisor a daily HTML email at 7:00 (CET)** with the calls that matter to their clients.
- **Exposes the data through an MCP server**, so an advisor can ask Claude Desktop things like *"which open grants fit this client?"*

## Architecture

```text
19 official sources (BOE, BDNS, CDTI, regional gazettes, EU…)
        │  daily, GitHub Actions
        ▼
Claude: relevance per company profile
        │
        ▼
PostgreSQL on Neon (companies, grants, alerts)
        │
        ▼
FastAPI on GCP Cloud Run
        │
        ├──> Daily HTML email
        └──> MCP server ──> Claude Desktop
```

<!-- TODO: replace with a diagram image in docs/architecture.png -->

## Daily pipeline

A GitHub Actions workflow runs every day at 7:00 CET:

1. Fetches newly published calls from every source.
2. Scores each grant against each client company profile with Claude.
3. Stores the resulting alerts in PostgreSQL.
4. Sends each advisor their daily email.

## How the classification works

Each (company, grant) pair is scored by three Claude Haiku classifiers that share a prompt but run at different temperatures. Their scores are averaged:

| Score | Decision |
|---|---|
| 70 or more | relevant, goes into the client's alerts |
| 20 to 70 | grey zone, sent to a critic step for review |
| below 20 | discarded |

Three cheap, varied opinions give a more stable score than a single call, and Haiku keeps the cost per pair low enough to check every grant against every client daily.

<!-- TODO: describe exactly what the critic step does and its maximum number of iterations -->

## MCP server

Three tools for Claude Desktop:

| Tool | What it does |
|---|---|
| `search_grants` | search open grants |
| `search_company_by_id` | look up a client company and its profile |
| `search_tenders` | search public tenders |

## Tech stack

| | |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy |
| Database | PostgreSQL (Neon) |
| LLM | Anthropic Claude (Haiku) |
| Frontend | React, TypeScript (Netlify) |
| Infrastructure | GCP Cloud Run, Netlify, GitHub Actions |
| Data | Apispain.es (BOE, BDNS, BORME) and other official sources |
| Integration | Model Context Protocol (MCP) |

## Screenshots

**The problem it solves**
![The problem](subvent2.jpg)

**How relevance is decided**
![AI engine](subvent1.jpg)

**Pricing**
![Pricing](subvent3.jpg)

## Results

<!-- TODO: fill with real numbers, or delete this section -->
- Grants processed per day: …
- Client companies tracked: …
- Classifier precision and recall on a hand-labelled set: …

## Contact

Alfredo Bescos · [LinkedIn](https://www.linkedin.com/in/alfredobb) · [GitHub](https://github.com/alfredo-bb)
