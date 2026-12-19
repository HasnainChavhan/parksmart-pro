# ParkSmart Pro — Parking Reservation & Occupancy Platform

A parking reservation prototype combining slot availability, account registration, reservation workflows, administrative views, and test-mode payment integration.

**Current status:** local prototype. Public booking, administrative access, payment and authorization flows require integration testing and secure configuration before deployment.

## Architecture

```mermaid
flowchart LR
  U[User interface] --> A[FastAPI API]
  A --> B[Booking and parking logic]
  B --> D[SQLAlchemy database]
  A --> W[WebSocket updates]
  A --> P[Test payment integration]
```

## Project layout

- `backend/`: FastAPI routes, request schemas, SQLAlchemy models and service configuration.
- `frontend/`: parking, registration and administration interfaces.
- `ml_service/`: computer vision service prototype.
- `docker-compose.yml`: local-service orchestration configuration.

## Local development

Clone the repository, create an isolated virtual environment inside `backend/` using Python 3.10 or later, review the dependency manifest, configuration and seed script before starting the API. Do not run the seed script against a shared or real database. Provision a unique administrator credential securely for any deployment, rotate all previously exposed credentials and use fresh development-only configuration. After configuration, the application entry point is `uvicorn main:app --host 127.0.0.1 --port 8000`. The frontend can be served from its directory with `python -m http.server 5500 --bind 127.0.0.1`.

## Deployment prerequisites

- Remove or rotate seeded and historical credentials; never use default administrator passwords.
- Configure a strong environment-supplied signing key and restrict allowed origins.
- Use a clean database and migrations; verify per-user access, concurrent slot reservations and cancellation.
- Test payment callbacks in a sandbox and validate authorization and idempotency before enabling live payment.
- Establish health checks, test coverage, monitoring, and a backup/restore plan.

The public [portfolio](https://hasnainchavhan.github.io/#projects) contains a scoped parking concept demonstration, not this full backend. See the [deployment and verification map](https://github.com/HasnainChavhan/HasnainChavhan.github.io/blob/main/docs/DEPLOYMENT_STATUS.md).
