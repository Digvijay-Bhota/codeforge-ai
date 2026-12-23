# CodeForge AI

[![CI](https://github.com/Digvijay-Bhota/codeforge-ai/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Digvijay-Bhota/codeforge-ai/actions/workflows/ci.yml)
[![Web](https://github.com/Digvijay-Bhota/codeforge-ai/actions/workflows/web.yml/badge.svg?branch=main)](https://github.com/Digvijay-Bhota/codeforge-ai/actions/workflows/web.yml)

An AI coding agent you can trigger from a GitHub comment, with a human approving **what it plans to do** and then **exactly what it pushes**.

Write `@codeforge` with an instruction on an issue or pull request. CodeForge reads the repository, writes a plan and waits. After the plan is approved it writes the code and runs the tests, then waits again. Only the exact changes a reviewer approves become a branch and a pull request.

> **Status: in progress, runs locally, not deployed.** Running a repository's tests is **off by default**. In that default setup, including the Docker Compose stack, a task plans, waits for approval and then stops with `EXECUTION_UNAVAILABLE` before writing any code. Code generation, testing and publishing need a worker host prepared for the [Docker](docs/security/docker-test-executor.md) or [gVisor](docs/security/gvisor-test-executor.md) test executor.

## How a task flows

```mermaid
flowchart TD
    A["@codeforge comment on GitHub"] --> B["Webhook API<br/>verifies signature and write access"]
    B --> C["Outbox and Redis queue"]
    C --> D["Worker: clone read-only,<br/>analyse, plan"]
    D --> E{"Reviewer approves<br/>the plan?"}
    E -- no --> X["Cancelled"]
    E -- yes --> G{"Test executor<br/>available?"}
    G -- no --> U["Stops: EXECUTION_UNAVAILABLE"]
    G -- yes --> F["Coding agent writes changes,<br/>tests run in a container"]
    F --> H{"Reviewer approves<br/>the exact changes?"}
    H -- no --> X
    H -- yes --> I["Branch, commit,<br/>pull request"]
```

## Engineering highlights

| Problem | How CodeForge handles it |
|---|---|
| Generated code must not reach a repository unreviewed | The publication approval is bound to a SHA-256 digest of every file, the commit message and the pull request text, and is checked again before pushing |
| A reviewer may lose access between approving and publishing | Write access is asked of GitHub again, without the cache, before each remote step |
| Broad GitHub tokens are risky | GitHub App installation tokens limited to one repository and the permissions that step needs; generation gets read-only access |
| A repository's tests are untrusted code | They run on a filtered copy of the workspace in a hardened Docker or gVisor container, or not at all, with no silent fallback to the host. A `host_unsafe` mode exists for development and test environments only |
| Messages get lost when a service restarts | Transactional outbox, job leases with heartbeats, and recovery of stale jobs |
| GitHub may deliver a webhook twice | Delivery IDs are unique, so a redelivery does not create a second task |
| Secrets can leak through errors and logs | Failure text is redacted before it is stored or sent to GitHub |

The coding agent is built on the OpenAI Agents SDK. Its file and Git tools go through a permission-checked registry in [`apps/api/app/mcp`](apps/api/app/mcp).

## Review console

[`apps/web`](apps/web) is a React console where a reviewer signs in with GitHub, follows each task's progress and activity, reads the proposed plan, opens every changed file and approves or rejects. It holds no authority of its own: the API makes every decision.

## Tech stack

| Area | Tools |
|---|---|
| API and worker | Python 3.12, FastAPI, Pydantic, SQLAlchemy, Alembic |
| AI | OpenAI Agents SDK, Model Context Protocol SDK |
| Data and queue | PostgreSQL 16, Redis 7 |
| Web console | React 18, TypeScript, Vite |
| Isolation | Docker, gVisor |
| Quality | pytest, Vitest, Ruff, mypy, ESLint, Bandit, GitHub Actions |

## Project layout

```
apps/api/    FastAPI app, worker, outbox dispatcher, agents, tests
apps/web/    Review console
sandbox/     Test executor image and gVisor tests
docs/        Deployment, task flow and security notes
infra/       Operational scripts
```

The other top-level folders are placeholders; each one's README says where the code actually lives.

## Run it locally

You need Docker with Docker Compose. Python 3.12 and Node.js 20+ are only needed to work outside Docker.

```bash
# Create .env (never overwrites an existing one)
cp -n .env.example .env

# Set POSTGRES_PASSWORD, REDIS_PASSWORD and JWT_SECRET_KEY in .env, each a separate value from:
python -c "import secrets; print(secrets.token_urlsafe(32))"

docker compose up --build -d

# First run: create the database tables
docker compose exec api alembic upgrade head
```

The console is at `http://localhost:3000` and the API at `http://localhost:8000`, both bound to 127.0.0.1 only. The Compose stack is for local development only and is not a production deployment.

Signing in needs a GitHub OAuth App, repository tasks need a GitHub App, and planning needs an OpenAI API key. The [deployment guide](docs/deployment.md#local-setup-step-by-step) covers each step.

## Tests

CI runs more than 1,800 API tests and 180 web tests, plus linting, type checks, migrations and security scans.

```bash
# API tests: use a PostgreSQL and Redis that may be wiped
pip install -r apps/api/requirements.txt
pytest

# End-to-end: signed comment to plan approval to the execution gate
pytest apps/api/tests/e2e

# Web console
cd apps/web && npm ci && npm test
```

The end-to-end test runs CodeForge's own code with GitHub and OpenAI replaced by local stand-ins, so it needs no keys and spends no model credit. It is not a live check against a real GitHub App and model. See [the task flow guide](docs/operations/github-task-flow.md#tests-and-what-they-need) for test settings.

## Not done yet

- A hosted deployment.
- Test execution inside the Compose stack.
- Automatic repair after failing tests: the loop exists but stays off until a stronger sandbox is available.
- Code search by embeddings; repository analysis is rule-based today.
- A benchmark harness for measuring agent quality.

## Documentation

- [Deployment and operations](docs/deployment.md)
- [From a GitHub comment to a finished task](docs/operations/github-task-flow.md)
- [Publication approval](docs/security/publication-approval.md)
- [Security notes](docs/security/README.md)
