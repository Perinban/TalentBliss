# TalentBliss Platform

Self-hosted full-stack job portal with a React frontend, Express API, PostgreSQL persistence, Python ingestion pipeline, CI, and controlled production deployment.

## Architecture

```text
GitHub Actions                         Production server
-----------------------------          -----------------------------
CI, tests, builds                      React production assets
parallel job ingestion       ----->    Express API on localhost
validated feed artifacts               PostgreSQL
protected release deploy               server-managed user sessions
                                       Cloudflare Tunnel
```

GitHub does not connect directly to PostgreSQL. External job feeds are validated first and then published through an authenticated, idempotent import API.

## Repository layout

```text
apps/
  web/                  React/Vite frontend
  api/                  Express API and authentication
database/
  migrations/           versioned PostgreSQL schema
pipeline/               Python ingestion/publishing package
deployment/
  scripts/              bootstrap, backup, and release tooling
  systemd/              service and timer units
docs/                   architecture, security, and deployment guides
.github/workflows/       CI and protected deployment workflows
```

## Tech stack

- React / Vite
- Node.js / Express
- PostgreSQL
- Python
- GitHub Actions
- systemd
- Cloudflare Tunnel

## Local requirements

- Node.js 22+
- npm
- Python 3.11+
- PostgreSQL 17

## Local setup

```bash
cp .env.example .env
createdb talentbliss
npm install
python3 -m pip install -e pipeline
npm run dev:api
```

In a second terminal:

```bash
npm run dev:web
```

The Vite development server proxies `/api` to the local API process.

## Verification

```bash
npm run lint
npm run test:api
npm run test:pipeline
npm run build
```

The API integration tests exercise registration, role onboarding, recruiter job creation, saved jobs, applications, status changes, protected sessions, and idempotent pipeline imports against a temporary PostgreSQL database.

## Authentication and security

TalentBliss uses:

- Argon2id password hashes;
- opaque random session tokens;
- hashed session tokens in PostgreSQL;
- Secure/HttpOnly cookies in production;
- CSRF tokens and origin checks; and
- role/ownership authorization in the API.

Email verification and password-reset delivery are not yet implemented and should be completed before unrestricted public registration.

## Data model

PostgreSQL owns users, companies, jobs, saved jobs, applications, sessions, and pipeline audit history. Job imports are handled through authenticated API batches rather than direct database access from GitHub Actions.

The broader ingestion flow is split across:

- `join_companies` for company discovery;
- `job-scraping-pipeline` for job collection; and
- `talentbliss-job-ingestion` for validated publication into TalentBliss.

## Production configuration

Public pull requests receive no production secrets. Deployment/import behavior is protected by GitHub environment configuration and explicit enablement variables.

See the detailed documentation before changing production infrastructure:

- `docs/architecture.md`
- `docs/security.md`
- `docs/deployment.md`
- `CONTRIBUTING.md`
- `SECURITY.md`

## License

TalentBliss is licensed under the MIT License. See `LICENSE`.
