# Inception

A containerized web infrastructure built as part of the 42 Network curriculum. The project explores Linux system administration, container networking, persistent storage, and service configuration using Docker and Docker Compose.

## Architecture

``` mermaid
flowchart TD
    U[Browser] -->|HTTPS| N[NGINX]
    N -->|FastCGI| W[WordPress / PHP-FPM]
    W --> M[MariaDB]
    W --> R[Redis]
    A[Adminer] --> M
    C[cAdvisor] -. Container metrics .-> D[Docker containers]
    M --> V1[(Database volume)]
    W --> V2[(WordPress volume)]
```

The diagram represents logical service relationships, rather than exact port mappings or network configuration.

## Services

  Service     Responsibility
  ----------- -------------------------------------------------------
  NGINX       HTTPS entry point and FastCGI gateway
  WordPress   Content management application served through PHP-FPM
  MariaDB     Relational database and persistent application data
  Redis       WordPress object caching
  Adminer     Database administration interface
  cAdvisor    Container resource usage and monitoring

## Features

-   Custom Dockerfiles for service images.
-   Multi-container deployment managed with Docker Compose.
-   TLS-encrypted access through NGINX.
-   Service isolation and communication through Docker networking.
-   Persistent volumes for application and database data.
-   Automatic restart policies for service recovery.
-   Redis-backed object caching and container monitoring.

## Getting started

### Prerequisites

-   Linux environment with Docker Engine and Docker Compose installed.
-   Git and Make (if using the project's Makefile).
-   A configured local domain, environment variables and any required secrets.

Clone this repository and enter its directory. Review the Compose configuration and Dockerfiles before starting the stack. Configure the required credentials and local hostname according to the repository configuration. Do not commit credentials or private keys.

From the directory containing the Compose file, the standard Docker Compose workflow is:

``` bash
docker compose up -d --build
docker compose ps
docker compose logs -f
```

Open the configured HTTPS domain in your browser. If the deployment uses a self-signed certificate, your browser may display a certificate warning.

To stop the infrastructure without deleting persistent volumes:

``` bash
docker compose down
```

## Verification

``` bash
# Inspect service status
docker compose ps

# Inspect service logs
docker compose logs

# Monitor resource usage
docker stats

# List networks and volumes
docker network ls
docker volume ls
```

Verify that WordPress loads over HTTPS, database content persists across container restarts, Redis caching is active, and the administration and monitoring interfaces are accessible through their configured endpoints.

## Engineering concepts

-   Container image construction and reproducible deployments
-   Linux service configuration and process lifecycle management
-   Docker networking and service discovery
-   TLS termination and FastCGI communication
-   Database persistence and application caching
-   Infrastructure monitoring and troubleshooting

## Project context

Developed as part of the Inception project at 1337 School (42 Network), with the goal of understanding how application infrastructure is assembled and operated at the service level.
