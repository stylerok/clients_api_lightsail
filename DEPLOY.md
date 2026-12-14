# Clients API — AWS Lightsail Deployment

## Repository

https://github.com/stylerok/clients_api_lightsail

## Public API

- Swagger UI: http://16.179.1.199:8000/docs
- Health: http://16.179.1.199:8000/health
- Version: http://16.179.1.199:8000/version

## Infrastructure

- Cloud provider: AWS Lightsail
- Instance: clients-api-server-v2
- Operating system: Ubuntu
- Region: Sydney (ap-southeast-2a)
- RAM: 2 GB
- CPU: 2 vCPUs
- Storage: 60 GB SSD
- Static public IPv4: 16.179.1.199
- Docker: 29.10.1
- Docker Compose: v5.8.1
- FastAPI and Uvicorn
- Python 3.13-slim
- PostgreSQL 16 with pgvector
- Persistent Docker volume: clients_api_postgres_data

## Server Preparation

An Ubuntu instance was provisioned on AWS Lightsail.

The server was accessed via SSH using key-based authentication. VS Code Remote SSH was used for remote development and server management.

Docker Engine and the Docker Compose plugin were installed. The ubuntu user was configured to run Docker without sudo.

The installation was verified successfully using:

    docker run --rm hello-world

A static public IPv4 address was attached to the instance, and TCP port 8000 was allowed in the Lightsail firewall.

## Deployment

Clone the repository:

    git clone https://github.com/stylerok/clients_api_lightsail.git
    cd clients_api_lightsail

Create the environment file:

    cp .env.example .env
    chmod 600 .env

Replace placeholder passwords and the secret key with strong, unique production values before deployment.

Build and start the services:

    docker compose up -d --build

Check container status:

    docker compose ps

The API listens on port 8000. PostgreSQL is accessible internally through the Docker Compose network using the service hostname db.

## Container Status

Verified on December 14, 2026, after restarting the Lightsail instance:

    NAME          IMAGE                    STATUS                   PORTS
    clients-api   clients_api-api          Up 7 minutes             0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
    clients-db    pgvector/pgvector:pg16   Up 7 minutes (healthy)   5432/tcp

Both containers started successfully. PostgreSQL passed its healthcheck.

![Docker Compose status](screenshots/02_docker_compose_status.png)

## Public API Verification

Swagger UI is accessible through the public static IP address.

![Public Swagger UI](screenshots/03_public_swagger.png)

The health endpoint was verified on December 14, 2026:

    curl -i http://127.0.0.1:8000/health

Response: HTTP 200 OK

    {"status":"ok","service":"Clients API"}

The version endpoint was also verified:

    curl -i http://127.0.0.1:8000/version

Response: HTTP 200 OK

    {"version":"1.1.0"}

## Authentication

JWT authentication was tested successfully through Swagger UI using a test user and an authenticated endpoint.

![Authenticated endpoint](screenshots/01_authenticated_endpoint.png)

## Database Verification

PostgreSQL 16.16 was verified after restarting the server.

All four required database tables are present:

- users
- orders
- products
- documents

Installed PostgreSQL extensions:

- plpgsql: 1.0
- vector: 1.0.0

The database is running inside the Docker Compose stack and uses a persistent named volume.

## Redeployment

A read-only GET /version endpoint was added and pushed to GitHub.

- Previous commit: dd1b93d
- Updated commit: d2e87be

The server was updated using:

    git pull && docker compose up -d --build

Before redeployment, GET /version returned HTTP 404.

After redeployment, it returned HTTP 200:

    {"version":"1.1.0"}

The updated endpoint was verified locally and publicly.

![Redeployment verification](screenshots/04_redeployment.png)

## Data Persistence

The following record counts were documented before and after application redeployment:

| Table | Before | After |
|---|---:|---:|
| users | 2 | 2 |
| orders | 0 | 0 |
| products | 0 | 0 |
| documents | 0 | 0 |

Both existing user IDs and roles were preserved. The PostgreSQL named volume remained unchanged.

![Data persistence verification](screenshots/05_data_persistence.png)

## Security

- The .env file is excluded from Git and Docker builds.
- Environment file permissions are restricted to 600.
- Database credentials and the JWT secret are managed through environment variables.
- PostgreSQL port 5432 is not publicly exposed.
- JWT authentication protects restricted endpoints.
- TCP port 8000 is allowed in the Lightsail firewall.
- Containers are configured with the unless-stopped restart policy.

This is an educational deployment using HTTP. HTTPS is recommended before production use.

## Conclusion

The containerized FastAPI application was successfully deployed to AWS Lightsail using Docker Compose and PostgreSQL with pgvector.

The application was updated through GitHub without losing existing user records.

The public Swagger UI, authentication, container health, redeployment and database persistence were documented.

After restarting the Lightsail instance, both containers started successfully, and the API remained accessible through its static public IP address.