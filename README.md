# Trade Workflow API

A RESTful backend API for managing fictional trading records, built with FastAPI, SQLAlchemy, and PostgreSQL.

This portfolio project demonstrates backend development, database integration, input validation, automated testing, and containerized application deployment.

## Tech Stack

- Python 3.12
- FastAPI
- Pydantic
- SQLAlchemy
- PostgreSQL
- SQLite for testing
- Docker & Docker Compose
- Pytest
- GitHub Actions

## Features

- Create, retrieve, update, and delete trading records
- Partial trade updates using PATCH
- Filter trades by symbol and side (BUY/SELL)
- Pagination using limit and offset
- Trade counting
- Aggregated notional reports grouped by symbol
- Input validation and error handling
- PostgreSQL data persistence
- Automated API testing
- Continuous integration with GitHub Actions

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check API health |
| POST | `/trades` | Create a trade |
| GET | `/trades` | List and filter trades |
| GET | `/trades/count` | Count trades |
| GET | `/trades/{trade_id}` | Retrieve a specific trade |
| PATCH | `/trades/{trade_id}` | Partially update a trade |
| DELETE | `/trades/{trade_id}` | Delete a trade |
| GET | `/reports/notional-by-symbol` | Get aggregated notional reports |

## Run with Docker

Configure the required database environment variables in a local `.env` file.

```bash
docker compose up -d --build
```

Open the interactive API documentation:

http://localhost:8000/docs

To stop the application:

```bash
docker compose down
```

## API Examples

### Create a Trade

```bash
curl -X POST http://localhost:8000/trades \
  -H "Content-Type: application/json" \
  -d '{"symbol":"AAPL","side":"BUY","quantity":10,"price":"187.50"}'
```

### Filter Trades

```bash
curl "http://localhost:8000/trades?symbol=AAPL&side=BUY&limit=10&offset=0"
```

### Partially Update a Trade

```bash
curl -X PATCH http://localhost:8000/trades/1 \
  -H "Content-Type: application/json" \
  -d '{"quantity":15}'
```

Only the specified fields are updated. The remaining trade data is preserved.

### Generate a Notional Report

```bash
curl http://localhost:8000/reports/notional-by-symbol
```

The report calculates the total notional value for each trading symbol:

`Notional Value = Quantity × Price`

## Automated Testing

The project currently includes 8 passing automated API tests covering:

- Trade creation, retrieval, reporting, and deletion
- Input validation
- Trade counting
- Filtering by symbol
- Filtering by side
- Partial trade updates
- Invalid update requests
- Updates of non-existent trades

Run tests in an isolated SQLite database using Docker:

```bash
docker compose run --rm --no-deps \
  -v "$PWD/tests:/app/tests:ro" \
  -e DATABASE_URL=sqlite:////tmp/trade_tests.db \
  api python -m pytest -q
```

The isolated test database protects existing PostgreSQL records from test-related modifications.

## Roadmap

- [x] REST API implementation
- [x] PostgreSQL integration
- [x] Docker containerization
- [x] Filtering and pagination
- [x] Partial trade updates
- [x] Automated API tests
- [x] GitHub Actions CI
- [ ] Trade change history (Audit Trail)
- [ ] Alembic database migrations
- [ ] PostgreSQL integration tests
- [ ] Authentication and authorization
- [ ] Structured logging
- [ ] AWS deployment

## Project Status

Active development.

This project is designed for educational and portfolio purposes. It uses fictional trading records and is not intended for production trading or real financial transactions.

Do not expose the API publicly without appropriate authentication, authorization, and secret management.
