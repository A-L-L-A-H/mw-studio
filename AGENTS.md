---
contract: "DOCUMENTATION_CONTRACT.md"
id: "AGENTS"
version: "1.0.0"
owner: "studio-team"
status: "implemented"
last_verified: "2026-12-07"
---
# AGENTS.md

mw-studio — Media & AI Studio.

## Exec

| Key | Value |
|---|---|
| Mode | Autonomous. Zero micro-confirmations on safe tasks. |
| Repo | `A-L-L-A-H/mw-studio` · branch `main` |
| Stack | Python |
| Profile | studio |
| Loop | `DISCOVER → PLAN → AUDIT → IMPLEMENT → VERIFY → DOCUMENT → PUSH → EVOLVE` |

## Language Standards

- **Python Ruff**: `ruff check .`
- **Python type-checking**: `ruff check --select type .` (if type hints exist)
- **Dependency auditing**: `pip audit` + pip-compile

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/health` | GET | Health check |

## Security

- Default-deny: every route needs a verified principal
- Only explicit public allowlist (`/health`, `/ready`, onboarding, non-prod `/docs`) is anonymous
- `company_id` on every row, derived from the principal and fail-closed
- Parameterized values only, plus a column/sort identifier allowlist
- No raw string queries; no arbitrary-SQL tool on the public surface

## Commands

- `python -m src.studio` — start the service
- `python -m pytest` — run all tests
- `python -m ruff check` — lint the codebase

## Documentation

- See `README.md` for service overview
- API docs at `/health` endpoint
- See `docs/` for deployment and operations guides

## Forbidden

- Do not claim formal certification or compliance without assessment evidence
- Do not collect unnecessary user data
