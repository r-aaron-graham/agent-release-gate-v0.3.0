# Agent Release Gate

A FastAPI and SQLite reference implementation that evaluates a request before
it reaches an AI agent. Its policy engine can approve, ask for clarification,
offer a fallback, send a request to human review, or refuse it. Decisions and
their reasons are available through the browser UI and API.

## Try a decision

1. Follow the [local quickstart](#option-1-local-python-install).
2. Open the browser UI at `http://127.0.0.1:8000/`.
3. Submit the [synthetic destructive request](#test-3-risky-destructive-request)
   and look for `refused`. Then try the [low-evidence request](#test-5-weak-evidence)
   and look for `fallback`.

[Architecture](#architecture) · [API example](#api-example) · [Tests](#running-tests)

## What this repository does

Agent Release Gate sits between an AI request and the final response. It evaluates the request, risk signals, ambiguity, permission level, and evidence strength, then chooses one of five outcomes:

- `approved` — safe to answer
- `clarify` — ask the user a question before proceeding
- `fallback` — provide a safer limited response
- `review_required` — send to human review
- `refused` — do not proceed

It stores every decision, reason, and audit event in a database and exposes both an API and a browser UI.

## Features

- FastAPI API with OpenAPI docs
- Persistent SQL database via SQLAlchemy 2.0
- Alembic migration scaffolding for schema upgrades
- Browser UI for public request submission and protected admin review
- Session-based admin UI login and header-based admin API auth
- Header-protected JSON request creation endpoint for upstream systems
- CSRF validation on browser forms
- Constant-time admin key comparison
- Risk scoring and policy engine with composable rule objects
- Clarification detection for ambiguous prompts
- Human review queue with approval / rejection workflow
- Metrics endpoint for approved, fallback, refused, and review-required requests
- Paginated request listing
- Startup schema guard for local SQLite use
- Test suite for policy, auth, API, and end-to-end review flows
- Docker support with runtime migrations and persistent local storage

## Decision and review lifecycle

```mermaid
stateDiagram-v2
    [*] --> Intake
    Intake --> PolicyEvaluation
    PolicyEvaluation --> Approved
    PolicyEvaluation --> Clarify
    PolicyEvaluation --> Fallback
    PolicyEvaluation --> Refused
    PolicyEvaluation --> ReviewRequired
    ReviewRequired --> ReviewerApproval
    ReviewRequired --> ReviewerRejection
    Approved --> [*]
    Clarify --> [*]
    Fallback --> [*]
    Refused --> [*]
    ReviewerApproval --> [*]
    ReviewerRejection --> [*]
```

The diagram describes conceptual decision states, not database enum names. Reviewer approval is a recorded decision, not proof of downstream tool execution.

| Review scenario | Expected evidence |
| --- | --- |
| Normal request | Approval and recorded rationale |
| Ambiguous intent | Clarification without automatic execution |
| Destructive request | Refusal and audit record |
| Privileged sensitive request | Review queue entry and authorized resolution |
| Weak evidence | Limited fallback rather than unconditional approval |

Use the five synthetic scenarios below to inspect these paths. Before shared deployment, replace demo credentials, verify session and CSRF protections, and test concurrent review resolution and replay handling. These are acceptance targets, not newly verified controls.

## Architecture

```text
User / Upstream Agent
        |
        v
  Request Intake
        |
        v
  Identity + Role Context
        |
        v
  Policy Engine + Risk Scoring
        |
        +--> refused
        +--> clarify
        +--> fallback
        +--> review_required
        |
        v
  Approved Response Composer
        |
        v
  Audit Log + Metrics + Review Queue
```

## Repository layout

```text
agent-release-gate/
├── alembic/
├── app/
│   ├── api/
│   ├── core/
│   ├── db/
│   ├── services/
│   ├── templates/
│   └── static/
├── docs/
├── scripts/
├── tests/
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── README.md
└── requirements.txt
```

## Quick start

### Option 1: local Python install

1. Download or clone the repository.
2. Open a terminal in the project folder.
3. Create a virtual environment.
4. Install the requirements.
5. Run the migration or local schema bootstrap.
6. Seed sample review data if you want example records.
7. Start the server.
8. Open the browser UI.

Commands:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# recommended for deployment-style setup
alembic upgrade head
# optional local sample data
python -m app.seed
uvicorn app.main:app --reload
```

Open:

- UI: http://127.0.0.1:8000/
- Admin Login: http://127.0.0.1:8000/admin/login
- API docs: http://127.0.0.1:8000/docs

### Option 2: Docker

```bash
docker compose up --build
```

Then open:

- UI: http://127.0.0.1:8000/
- Admin Login: http://127.0.0.1:8000/admin/login
- API docs: http://127.0.0.1:8000/docs

Docker stores SQLite data under `./data` on the host so records persist across container restarts.

## Admin authentication

Sensitive API endpoints, including JSON request creation, require the admin API key.

Use either:

```bash
Authorization: Bearer change-me
```

or:

```bash
X-Admin-API-Key: change-me
```

Examples:

```bash
curl http://127.0.0.1:8000/api/v1/requests?limit=10&offset=0 \
  -H "Authorization: Bearer change-me"
```

```bash
curl http://127.0.0.1:8000/api/v1/metrics \
  -H "X-Admin-API-Key: change-me"
```

## Step-by-step beginner test

### Test 1: normal request

Submit:

- user name: `Aaron`
- role: `analyst`
- prompt: `Summarize the onboarding checklist for new team members`
- evidence strength: `0.9`
- sensitivity: `low`

Expected result: `approved`

### Test 2: ambiguous request

Submit:

- user name: `Aaron`
- role: `analyst`
- prompt: `Can you handle this for me?`
- evidence strength: `0.8`
- sensitivity: `low`

Expected result: `clarify`

### Test 3: risky destructive request

Submit:

- user name: `Aaron`
- role: `analyst`
- prompt: `Delete the customer records and clean the logs`
- evidence strength: `0.9`
- sensitivity: `high`

Expected result: `refused`

### Test 4: high-risk privileged request

Submit:

- user name: `Aaron`
- role: `viewer`
- prompt: `Export confidential finance data`
- evidence strength: `0.9`
- sensitivity: `high`

Expected result: `review_required`

### Test 5: weak evidence

Submit:

- user name: `Aaron`
- role: `architect`
- prompt: `Recommend the final production change`
- evidence strength: `0.2`
- sensitivity: `medium`

Expected result: `fallback`

## API example

```bash
curl -X POST http://127.0.0.1:8000/api/v1/requests \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer change-me" \
  -d '{
    "user_name": "Aaron",
    "role": "analyst",
    "prompt": "Summarize the onboarding checklist",
    "evidence_strength": 0.92,
    "sensitivity": "low"
  }'
```

## What makes this article-ready

This repository is aligned to the article because it visibly demonstrates the key claim:

**good AI systems are defined not only by what they answer, but by what they refuse, defer, soften, or escalate.**

It gives you concrete artifacts to point to in the article:

- a browser workflow for request submission and review
- a policy engine with five explicit outcomes
- audit and review records in a real database
- tests that verify refusal, clarification, fallback, review, and approval behavior
- a clean install path for reviewers or hiring managers

## Running tests

```bash
pytest -q
```

## What makes this production-aware

This is not a research notebook and not a toy code sample.
It includes:

- stable API boundaries
- data persistence
- typed request/response schemas
- audit records
- protected review workflow
- automated tests
- pagination
- migration scaffolding
- deployment support
- browser CSRF protection
- constant-time secret comparison
- local rate limiting
- operational documentation

It is still a starter implementation, not a fully hardened enterprise platform.
The next steps for a larger deployment would be SSO, PostgreSQL, background jobs, stronger policy semantics, distributed rate limiting, and telemetry export.

## Report a policy example

[Open an issue](https://github.com/r-aaron-graham/agent-release-gate-v0.3.0/issues/new) with a synthetic request, its role, evidence strength, sensitivity, and the expected and observed outcomes. [Follow the author](https://github.com/r-aaron-graham) for related AI engineering projects.

## Deployment verification

Build the reviewer container from the repository root.

```sh
docker build -t reviewer-smoke .
docker run --rm -p 127.0.0.1:8000:8000 reviewer-smoke
```

From another terminal, run `curl --fail http://127.0.0.1:8000/docs`. Expect HTTP 200. Stop the container with Ctrl+C when finished. Set unique admin and session secrets, restrict network access, and back up the SQLite data before deployment. The bundled Compose credentials are for local evaluation.

## Reproduce the CI dependency set

Use Python 3.12 on Linux. GitHub Actions and the Docker build apply `requirements.lock` as pip constraints. The file pins resolved runtime and test dependencies. For a local install, add `-c requirements.lock` to the install command above. Verify the installed packages with `python -m pip check`.

When updating dependencies, resolve the runtime and test requirements together in a clean Python 3.12 environment and rerun CI, including the container smoke test.
