# Máquina de Precatórios

[Português](README.pt-BR.md)

An open-source, self-hostable platform for finding, pricing and negotiating Brazilian court-ordered government debt (*precatórios*), with protections for the creditor built in.

| Dashboard | Explainable price | Public verification page |
|---|---|---|
| ![](docs/telas/02-painel.jpg) | ![](docs/telas/06-lead.jpg) | ![](docs/telas/09-verificacao-publica.jpg) |

Screenshots use fictional data.

## Why it exists

When a Brazilian court orders a government to pay someone, the debt becomes a *precatório* (or an *RPV*, for smaller amounts). Creditors can wait years for the money. Many sell the claim at a discount, often without a clear way to judge the offer or to know whether the buyer is real.

The information is public, but scattered across court gazettes, case databases and payment lists. This project brings it together for companies that buy these claims, and makes the offer explainable and verifiable for the person selling.

## What it does

- **Collects public data:** the national court gazette (DJEN), case data from DataJud (CNJ), and official payment lists (DEPRE/TJSP, labor courts, federal budget).
- **Reads legal text with Claude:** a free regex triage runs first, then structured extraction. Every field is validated again before it is saved. Off by default.
- **Explains the price:** compares selling now, waiting, and the state settlement, and shows each step of the calculation.
- **Verifies the contact:** the creditor enters a code on a public page to see which company made contact and what it offered.
- **Manages the negotiation:** sales pipeline, proposals with approval limits, WhatsApp inbox, and assignment documents.

## Safeguards

- WhatsApp templates go only to people who opted in, and opt-outs are honored.
- AI-written replies are drafts. A person must review and send them. Drafts that ask for money or passwords are discarded.
- Phone, email and CPF (tax ID) are encrypted with AES-256-GCM, and revealing a contact is rate-limited and audited.
- Data is isolated per tenant with Postgres row-level security.
- The gazette collector respects rate limits and stops when the source blocks it.

[`SECURITY.md`](SECURITY.md) (Portuguese) lists each threat, its control and the test that covers it.

## Status

The project is new. The modules above are implemented and tested against simulated external services. Before relying on the gazette collector, check that the live source responds from your server:

```bash
cd backend && uv run python -m worker sonda TJSP
```

Price correction rules are configurable assumptions, not legal or financial advice. If you run this platform, you are responsible for complying with LGPD (Brazil's data protection law), the terms of each data source and WhatsApp's policies.

## Run it locally

You need Python 3.13 with [uv](https://docs.astral.sh/uv/), Node 22, Postgres 16 and `redis-server`.

```bash
(cd frontend && npm ci --ignore-scripts)
scripts/dev-ambiente.sh
```

The script creates the database, generates local keys and loads fictional data. Then run each command in its own terminal, from the repository root, after `source .dev/dev.env`:

```bash
redis-server --port 6390 --save '' --appendonly no
```

```bash
cd backend && uv run uvicorn dev.auth_local:app --host 127.0.0.1 --port 9999
```

```bash
make dev-api
```

```bash
make dev-front
```

Open http://localhost:5173 and sign in with `gestor@demo.local` / `demo-precatorios-2026` (local demo account).

## Tests

```bash
make testes
```

This runs linting, type checks, and the database, API, worker and frontend tests.

## Code map

| Path | Contents |
|---|---|
| `backend/app` | FastAPI API; pricing and scoring rules are in `app/dominio` |
| `backend/worker` | Collectors, AI extraction, WhatsApp and follow-ups |
| `frontend` | React app and the public verification page |
| `supabase/migrations` | Schema, row-level security and audited functions |
| `docs` | Database decisions, deployment guide and screenshots (Portuguese) |

Code and detailed docs are in Portuguese. Issues and pull requests are welcome in Portuguese or English.

## License

[GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`). You may use, study, modify and distribute it, including commercially. If you offer a modified version over a network, you must make its source available to its users.
