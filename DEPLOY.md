# Clients API — AWS Lightsail Deployment

## Repository

https://github.com/stylerok/clients_api_lightsail

## Public API

- Swagger UI: http://16.179.1.199:8000/docs
- Health: http://16.179.1.199:8000/health
- Version: http://16.179.1.199:8000/version

## Infrastructure

- AWS Lightsail Ubuntu instance
- Docker 29.10.1
- Docker Compose v5.8.1
- FastAPI and Uvicorn
- Python 3.13-slim
- PostgreSQL 16 with pgvector
- Persistent Docker volume: clients_api_postgres_data

## Deployment

Clone the repository:

    git clone https://github.com/stylerok/clients_api_lightsail.git
    cd clients_api_lightsail

Create the environment file:

    cp .env.example .env
    chmod 600 .env

Replace placeholder passwords and the secret key
with strong, unique values before deployment.

Build and start the services:

    docker compose up -d --build

Check container status:

    docker compose ps

The API listens on port 8000.
PostgreSQL is accessible internally through
the Docker Compose network.

## Verification

- Docker hello-world executed successfully without sudo.
- API container is running.
- PostgreSQL container is healthy.
- The pgvector extension is installed.
- Database tables: users, orders, products, documents.
- Swagger UI is publicly accessible.
- JWT authentication was tested successfully.

## Redeployment

A read-only GET /version endpoint was added
and pushed to GitHub.

Previous commit: dd1b93d
Updated commit: d2e87be

The server was updated using:

    git pull && docker compose up -d --build

Before redeployment, GET /version returned HTTP 404.
After redeployment, it returned HTTP 200:

    {"version":"1.1.0"}

The updated endpoint was verified locally and publicly.

## Data Persistence

| Table | Before | After |
|---|---:|---:|
| users | 2 | 2 |
| orders | 0 | 0 |
| products | 0 | 0 |
| documents | 0 | 0 |

Both existing user IDs and roles were preserved.
The PostgreSQL named volume remained unchanged.

## Security

- The .env file is excluded from Git and Docker builds.
- Database credentials are managed through environment variables.
- PostgreSQL port 5432 is not publicly exposed.
- JWT authentication protects restricted endpoints.
- TCP port 8000 is allowed in the Lightsail firewall.

This is an educational deployment using HTTP.
HTTPS is recommended before production use.

## Conclusion

The containerized FastAPI application was successfully
deployed to AWS Lightsail, updated through GitHub,
and verified without losing existing user records.
