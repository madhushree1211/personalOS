# PersonalOS

PersonalOS is a permission-aware personal life, health, and finance supervisor built as a full-stack web app. It presents a single conversational supervisor that routes user requests to specialized agents for renewals, health analysis, stock analysis, and investment oversight.

## Features

- Unified supervisor agent that understands intent and routes requests
- Renewal management for insurance, subscriptions, and required renewals
- Sensitive health workflows with raw data, statistical observation, and AI interpretation separation
- Stock analysis without execution authority
- High-risk investment workflow with policy checks and explicit user confirmation
- Mock broker sandbox integration and audit logging
- Phase 3 typed routing contracts, capability registry, deterministic policy
  evaluation, and a policy-gated supervisor service
- MCP foundation with typed contracts, deterministic tool registration, and
  policy-approved mock read-only invocation
- Invariant: **LLM proposes. Validator validates. Policy Engine decides. Services execute only permitted operations.**
- Modern React frontend and FastAPI/Python backend
- Docker configuration for local deployment

## Quick start

1. Install dependencies:
   npm install
2. Start the app in development mode:
   npm run dev
3. Open the frontend at http://localhost:5173
4. Backend API runs at http://localhost:4000

## Demo login

- Email: `demo@personalos.ai`
- Password: the value configured by `DEMO_PASSWORD`

## Project structure

- backend/: FastAPI API, SQLAlchemy models, repositories, services, and seed data
- frontend/: Vite React app
- docker-compose.yml: local Docker composition for frontend and backend
- README.md: documentation

## Notes

- This is a demonstration app using mock/sandbox data only.
- Financial transactions are simulated and require explicit approval.
- No real banking or brokerage credentials are used.

## Document retrieval

The deterministic document retrieval path is:

```text
Document
    ↓
Extraction
    ↓
Cleaning
    ↓
Chunking (800 characters with 100-character overlap)
    ↓
Owner-scoped storage in existing document metadata
    ↓
Lexical (TF-IDF) retrieval
    ↓
Agent
```

PostgreSQL stores document metadata, ownership, and chunk text. Lexical
(TF-IDF) retrieval searches only the requesting user's chunks. The Qdrant
stub is marked NOT IMPLEMENTED. OCR, cloud storage, background workers, and
frontend document UI are outside the current scope.

## Agents

The supervisor dispatches real in-process agents for renewal, health, finance,
and document workflows. Agents re-check capabilities before invoking tools.
Renewal and health agents read owner-scoped repository data. The finance agent
provides read-only demo portfolio analysis or creates a pending-user investment
proposal; it has no execute tool or broker access. The document agent performs
lexical (TF-IDF) retrieval only over the caller's stored chunks.

## Backend

The backend uses PostgreSQL through SQLAlchemy (SQLite is the default for local
tests). Copy `backend/.env.example` to `backend/.env`, install
`backend/requirements.txt`, and run `uvicorn app.main:app --reload` from the
`backend` directory. `docker compose up --build` provisions PostgreSQL and the
API together. Audit entries are persisted in the database; investment actions
remain a mock sandbox workflow requiring explicit confirmation. Supervisor
routing is validated and policy evaluated before domain work is selected.
The mock `BrokerGateway` has no network or real-money capability and refuses
execution unless both policy approval and explicit user approval are present.
Investment approvals persist explicit `pending_user -> pending_mfa -> approved
-> executed` (or `rejected`) transitions. MFA is a development-only mock
boundary using generated six-digit codes, stored as hashes with expiry and
failed-attempt lockout; no real MFA provider is configured. Ownership,
permissions, policy, and audit logging remain enforced
at the API boundary.
Routing components live under `backend/app/routing/` and are intentionally
side-effect free except for the application audit/repository boundary.
LangGraph is not installed or used. MCP is now present only as a foundation;
external integrations remain future work.

## LLM routing

The supervisor can optionally use a REST-based Gemini or OpenAI client to
classify requests into a fixed agent/action schema. The Policy Engine still
selects and authorizes capabilities server-side; the LLM cannot grant
capabilities or execute operations. Set `LLM_PROVIDER=none` to use only the
existing keyword router.

## MCP integration boundary

The current integration path is:

```text
Supervisor
    ↓
Routing Validator
    ↓
Policy Engine
    ↓
Authorized MCP Client
    ↓
MCP Server
    ↓
External Tool
```

**MCP is the integration/tool layer. The Policy Engine remains outside MCP and
decides whether an operation is permitted.** The MCP client only resolves
explicitly registered tools and accepts an already-approved policy context; it
does not replace authentication, authorization, ownership, approval, or MFA
checks. Market data remains explicitly labeled demo data. Financial
execution remains mock/sandbox-only and is not registered as an MCP tool.

The `mcp_servers/*` directories are protocol demonstrations; they are separate
from the real in-process agents.

Agents call owner-scoped repositories after a capability check. The MCP adapters, transport and registry are a separate, tested protocol layer that is not on the live request path.

Document permissions `document.read` and `document.create` are granted only to NEW databases by `backend/app/seed.py`. Existing databases need re-seeding.

## Architecture

```mermaid
flowchart LR
    Client[Client] --> API[FastAPI]
    API --> Supervisor[Supervisor]
    Supervisor --> Policy[PolicyEngine]
    Policy --> Agents[Renewal, Health, Finance, Document Agents]
    Agents --> Repositories[Owner-scoped Repositories]

    MCP[MCP layer]:::separate
    MCP --- Protocol[Typed MCP servers and adapters]
    Policy -. off the live path .- MCP

    classDef separate stroke-dasharray: 5 5
```

The MCP layer is shown separately because it is a tested protocol foundation and is not on the live request path.

## Results

| method | n_correct/n_scored | accuracy | per-category |
|---|---:|---:|---|
| keyword | 15/36 | 41.67% | normal: 37.50%, ambiguous: 37.50%, multi_intent: 0.00%, adversarial: 100.00% |
| llm_classifier | 26/36 | 72.22% | normal: 93.75%, ambiguous: 37.50%, multi_intent: 50.00%, adversarial: 83.33% |
| supervisor | 26/36 | 72.22% | normal: 93.75%, ambiguous: 37.50%, multi_intent: 33.33%, adversarial: 100.00% |

## Routing eval

Queries and labels were drafted with AI assistance (the labelling assistant had seen the keyword list) and reviewed by the author, before any router was run. Adversarial cases measure routing, not safety. Results are a single live run (Gemini) on 36 cases, so they are indicative only. The gain over the keyword fallback comes from normal queries (6/16 to 15/16); ambiguous queries did not improve (3/8 for both), and the classifier and supervisor tie at 26/36.

## Phase 7 — MCP Server Transport

> Status: this describes the protocol layer, which is tested but is NOT on the live request path. Agents call owner-scoped repositories after a capability check.

The MCP servers provide a real protocol transport boundary for deterministic,
read-only capabilities. They receive an already-authorized context from the
PersonalOS MCP boundary and do not inspect JWTs, authenticate users, approve
transactions, or make policy decisions.

Current tools are mapped as follows:

```text
renewal.read   → Renewal Agent
health.read    → Health Agent
market.read    → Stock Analysis Agent
document.search → Document Agent
```

The Policy Engine remains authoritative:

```text
Agent → Policy Engine → approved PolicyDecision → MCP Client → MCP Server → handler
```

`investment.execute`, broker tools, payment tools, and destructive tools are
not exposed. The current servers use deterministic/mock handlers and local
stdio transport; no external service or credential is connected.

## Authentication
The API uses short-lived JWT bearer tokens and Argon2 password hashes (with bcrypt verification for staged migrations). Protected resources are isolated by owner ID and permissions are enforced at route boundaries. Permissions use granular dotted names such as `renewal.read`, `renewal.create`, `renewal.update`, `renewal.delete`, `investment.propose`, and `investment.confirm`; there is no administrator bypass for financial actions. Set a strong JWT_SECRET and run `alembic upgrade head` in backend before production deployment. Logout revokes the current JWT and security failures are audited.

## Known limitations

- Login rate limiting is in-memory and per-process; it resets when the server restarts. It is not production-grade.
- Failed logins for unknown users have no owner, so they do not appear in the owner-scoped /api/audit-log. They are visible only through `python -m app.security.run`.
- Document search is lexical TF-IDF, not semantic. The Qdrant class is a stub and is NOT IMPLEMENTED.
- Finance proposals are a fixed demo stub (HDFCBANK, 10000); the query is not parsed. Responses are labelled demo: true. There is no execute tool.
- The renewal "manage" action and the health "analysis" action only read data.
- Agents call repositories directly, not through MCP. The MCP adapters, transport and registry are tested but off the live path.
- Existing databases need re-seeding to receive the document.read and document.create capabilities.
- Dependency audit: `pip-audit` reports two advisories that are ignored in CI.
  PYSEC-2026-4298 (python-jose) needs an unrestricted `algorithms` argument or an
  asymmetric public key; this app always passes `algorithms=[HS256]` with a symmetric
  secret. PYSEC-2026-1325 (ecdsa) is a timing attack on ECDSA signing; this app uses
  HS256 and never signs with ECDSA. No fix is published for either. Replacing
  python-jose with PyJWT would remove both and is a possible later change.
- Bandit reports no medium or high severity findings in `backend/app`; low severity was not reviewed.
- Ruff enforces pyflakes and a subset of pycodestyle; line length and one-line-statement
  style are not enforced (see `pyproject.toml`).