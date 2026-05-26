# NFT Portfolio Dashboard

Comprehensive NFT portfolio management with floor tracking, rarity ranking, and PnL analysis across multiple marketplaces

## Features

- Real-time data aggregation across multiple chains
- Advanced analytics and risk scoring
- Customizable alerts and notifications
- RESTful API with comprehensive documentation
- Docker support for easy deployment

## Supported Chains

- Ethereum
- Arbitrum
- Polygon
- Base
- BSC / Avalanche

## Architecture

- **Python Engine** — Core analysis, data fetching, risk models
- **Go Scanner** — High-performance on-chain data collection
- **Next.js Frontend** — Dashboard UI with real-time updates
- **PostgreSQL** — Persistent data storage
- **Redis** — Caching and rate limiting

## Quick Start

```bash
# Docker
docker-compose up -d

# Local
./src/scripts/setup.sh
make run
```

## API

See [docs/API.md](docs/API.md) for full API documentation.

## Development

```bash
make test    # Run all tests
make lint    # Lint all code
make build   # Build for production
```

## Acknowledgments

Built with MiMo V2.5

## License

MIT
