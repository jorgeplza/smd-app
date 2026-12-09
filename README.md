# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

    cp .env.example .env
    docker compose up --build

Set a password in `.env` first. The page runs on http://localhost:8080 and the API on http://localhost:8000.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

jorgeplza
