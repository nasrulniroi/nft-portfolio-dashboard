# NFT Portfolio Dashboard

## Development Tools
- Claude Code for code generation and review
- Hermes Agent for automation and deployment

## Project Structure
- `src/engine/` — Python: core logic, data fetching, analysis
- `src/scanner/` — Go: on-chain data collection
- `src/web/` — Next.js 14: dashboard UI
- `src/db/` — PostgreSQL schema and migrations
- `tests/` — Test suites for all components
- `docs/` — Documentation

## Commands
- `make test` — Run all tests
- `make build` — Build all components
- `make run` — Start all services

## Conventions
- Python: type hints, PEP 8, Google docstrings
- Go: standard conventions, table-driven tests
- TypeScript: strict mode, Tailwind CSS, functional components
- All API responses: `{ data, error, timestamp }`
