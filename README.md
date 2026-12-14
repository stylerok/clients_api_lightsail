# Clients API

A containerized REST API for user authentication, product catalog and order management, deployed on AWS Lightsail using Docker Compose and PostgreSQL with pgvector.

## Live API

- Swagger UI: http://16.179.1.199:8000/docs
- ReDoc: http://16.179.1.199:8000/redoc
- Health: http://16.179.1.199:8000/health
- Version: http://16.179.1.199:8000/version

Current application version: 1.1.0.

## Technologies

- Python 3.13
- FastAPI
- Uvicorn
- PostgreSQL 16
- pgvector
- SQLAlchemy
- Pydantic
- JWT authentication
- Docker
- Docker Compose
- AWS Lightsail
- Pytest
- HTTPX

## Features

- User registration and authentication
- Secure password hashing
- JWT-based authorization
- User profile endpoint
- Product catalog
- Order creation and management
- Role-based access control (member/admin)
- Input validation
- Automated API tests
- API demonstration script
- Containerized application and database
- Persistent PostgreSQL storage
- Database healthcheck
- Automatic container restart policy
- Application health and version endpoints
- Public cloud deployment

## Architecture

The application consists of two Docker Compose services:

| Service | Container | Purpose |
|---|---|---|
| api | clients-api | FastAPI application |
| db | clients-db | PostgreSQL 16 with pgvector |

The API communicates with PostgreSQL through the internal Docker Compose network using the hostname `db`.

The API exposes TCP port 8000. PostgreSQL is not exposed publicly.

Database records are stored in a persistent Docker named volume.

The database schema includes four tables: users, orders, products and documents.

## Project Structure

```text
clients_api/
├── app/
│   ├── __init__.py
│   ├── auth.py
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   └── schemas.py
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_orders.py
│   └── test_quality.py
├── screenshots/
│   ├── 01_authenticated_endpoint.png
│   ├── 02_docker_compose_status.png
│   ├── 03_public_swagger.png
│   ├── 04_redeployment.png
│   ├── 05_data_persistence.png
│   └── README.md
├── .dockerignore
├── .env.example
├── .gitignore
├── DEPLOY.md
├── Dockerfile
├── docker-compose.yml
├── demo.py
├── pytest.ini
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

## Quick Start with Docker

### Prerequisites

- Git
- Docker Engine
- Docker Compose plugin

### Clone the repository

```bash
git clone https://github.com/stylerok/clients_api_lightsail.git clients_api
cd clients_api
```

### Configure environment variables

```bash
cp .env.example .env
chmod 600 .env
```

The environment file contains the following variables:

```env
POSTGRES_USER=clients_user
POSTGRES_PASSWORD=change_me_db_password
POSTGRES_DB=clients_db
SECRET_KEY=change_me_secret_key
```

Replace placeholder passwords and the secret key with strong, unique values before starting the application.

Use a URL-safe database password because Docker Compose constructs the database connection URL from the environment variables.

Docker Compose automatically configures `DATABASE_URL` using the internal database hostname `db`.

Never commit the actual `.env` file or expose secret values.

### Build and start

```bash
docker compose up -d --build
```

### Check container status

```bash
docker compose ps
```

### Enable pgvector

For a new database, enable the vector extension:

```bash
docker compose exec db psql -U clients_user -d clients_db -c "CREATE EXTENSION IF NOT EXISTS vector;"
```

Adjust the database username and name if you changed the default configuration.

### Verify the application

```bash
curl http://127.0.0.1:8000/health
```

Expected response:

```json
{"status":"ok","service":"Clients API"}
```

Check the application version:

```bash
curl http://127.0.0.1:8000/version
```

Expected response:

```json
{"version":"1.1.0"}
```

Local API documentation:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

### View application logs

```bash
docker compose logs --tail=100 api
```

### Stop the application

```bash
docker compose down
```

The database volume is preserved when stopping the application.

Do not use `docker compose down -v` unless you intentionally want to remove the database volume and its stored data.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /health | Application health status |
| GET | /version | Application version |
| POST | /register | Register a user |
| POST | /token | Authenticate and obtain JWT |
| GET | /me | Get current user profile |
| GET | /products | List products |
| GET | /products/{product_id} | Get product details |
| POST | /orders | Create an order |
| GET | /orders | List orders |
| GET | /orders/{order_id} | Get order details |
| PATCH | /orders/{order_id} | Update order status |
| DELETE | /orders/{order_id} | Delete an order |

## Authorization

The API uses JWT Bearer tokens.

- Members can view their own orders and cancel them.
- Administrators can access all orders and manage order statuses.
- Only administrators can delete orders.

## Local Development Without Docker

A running PostgreSQL instance is required for local development.

Create a `.env` file with the following variables:

```env
DATABASE_URL=postgresql+psycopg2://USER:PASSWORD@localhost:5432/DATABASE_NAME
TEST_DATABASE_URL=postgresql+psycopg2://USER:PASSWORD@localhost:5432/clients_test
SECRET_KEY=YOUR_SECRET_KEY
```

Replace the placeholder values with your local database configuration.

### Windows PowerShell

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install development dependencies:

```bash
pip install -r requirements-dev.txt
```

Start the development server:

```bash
fastapi dev app/main.py
```

## API Demo

The project includes `demo.py`, a demonstration script that tests the main API workflow using HTTPX.

Start the local API server before running the demonstration.

```bash
python demo.py
```

The demonstration includes:

- User registration
- Authentication and JWT token generation
- Access to the current user profile
- Retrieving products
- Creating an order
- Retrieving the user's orders
- Retrieving a specific order

The demonstration requires suitable product records in the database.

Expected final message:

```text
DEMO COMPLETED SUCCESSFULLY
```

## Automated Tests

Use a dedicated PostgreSQL test database.

- The test database must exist before running tests.
- Tables are created automatically before each test and dropped afterward.
- Configure `TEST_DATABASE_URL` to point to the isolated test database.
- Never use the main application or production database for testing.

Run the tests:

```bash
pytest -v
```

### Previously Recorded Test Results

```text
47 passed in 19.82s
```

These results were recorded during previous application testing.

## AWS Lightsail Deployment

The application is deployed on an Ubuntu instance with a static public IPv4 address.

The deployment includes:

- Docker Engine and Docker Compose
- PostgreSQL 16 with pgvector
- Persistent database storage
- Public Swagger UI
- Environment-based configuration
- Automatic container restart policy
- Database healthcheck

### Redeployment

Update the application from GitHub:

```bash
git pull && docker compose up -d --build
```

Application redeployment and database persistence were successfully verified.

For complete deployment instructions and verification evidence, see [DEPLOY.md](DEPLOY.md).

## Deployment Verification

![Public Swagger UI](screenshots/03_public_swagger.png)

Additional verification screenshots are available in the [screenshots directory](screenshots/).

## Security

- Environment secrets are excluded from Git.
- The `.env` file is excluded from Docker image builds.
- Passwords are stored as hashes.
- JWT authentication protects restricted endpoints.
- Role-based authorization restricts administrative operations.
- PostgreSQL is accessible through the internal Docker network.
- Automated tests must use a separate database.

The public deployment currently uses HTTP for educational purposes. HTTPS is recommended before production use.

## Project Status

The application has been successfully containerized, deployed to AWS Lightsail, and updated through GitHub.

Public API access, authentication, container health, application redeployment and database persistence have been documented and verified.