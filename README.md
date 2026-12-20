# HookFlow

### Reliable webhook delivery and event management

HookFlow is a small webhook delivery platform built with FastAPI, PostgreSQL, Redis, Celery, and React. A source application submits an event to HookFlow; HookFlow stores it, queues delivery in the background, and sends it to a registered destination. If delivery fails temporarily, HookFlow retries and records each attempt.

> The dashboard's **Send Test Webhook** form is a convenience for testing. A real source application can submit events directly to the API.

## Features

- Register, update, enable, and disable destination endpoints.
- Validate and store incoming events.
- Reject duplicate submissions using a unique event ID.
- Deliver events asynchronously through Celery and Redis.
- Retry transient delivery failures up to **3 attempts per delivery cycle**, with exponential backoff (5 seconds, then 10 seconds by default).
- Record delivery status, response code, errors, timing, and attempt history.
- Manually retry failed events while retaining their previous history.
- Sign outgoing webhooks with HMAC-SHA256.
- Monitor events and endpoints in a React dashboard.
- Test delivery and retry behavior with a built-in receiver simulator.

## How it works

The source application submits an event to the HookFlow API. HookFlow saves it in PostgreSQL and queues delivery through Redis. A Celery worker sends it to the destination and records the result. The React dashboard reads event and endpoint information from the API.

HookFlow confirms that it has accepted an event before the background worker delivers it, so the source does not have to wait for the destination. Delivery is **at least once**: destinations should use the event ID to avoid processing the same event twice.

## Technology

| Area | Technologies |
|---|---|
| Backend API | Python, FastAPI, Pydantic |
| Database | PostgreSQL, SQLAlchemy |
| Background jobs | Celery, Redis |
| Dashboard | React, JavaScript, Vite, CSS |
| Tests and API checks | Pytest, Postman |
| Local deployment | Docker, Docker Compose, Nginx |

## Run with Docker

### Requirements

- Docker Desktop with Docker Compose
- Git, if cloning the repository

### Start

Start Docker Desktop, open PowerShell in the project folder, and start the services with Docker Compose. If you have not created a local environment settings file, copy the example settings first. Wait for PostgreSQL and Redis to report healthy and for the backend, worker, and frontend to start.

| Service | Address |
|---|---|
| Dashboard | http://localhost:3000 |
| API documentation (Swagger) | http://localhost:8000/docs |
| API health check | http://localhost:8000/health |

To stop the services, stop the Compose project without removing its database volume. The database is stored in a Docker volume and remains there when the services stop. Do not remove the volume if you want to keep your data.

### Try the built-in receiver

1. Open the dashboard and go to **Endpoints**.
2. Use the existing built-in receiver if it is listed as a destination. Its container address is intended for use inside the Docker network.
3. Go to **Test Bench**. Use **Send Test Webhook** to submit an event.
4. Check **Events**, **Delivery Logs**, and **Received Webhooks** to see what happened.
5. To see retries, turn on **Simulate Failures** and select a failure mode. Turn it off when finished.

The built-in receiver address works only between containers on the Compose network; it is not a public destination address.

## Send an event from a source application

Register a destination first. A real source application submits its event to HookFlow's event API and includes the event type, destination, and event data. The event ID is generated automatically if omitted. Reusing an ID is rejected as a duplicate. HookFlow confirms when the event is saved and queued; check the dashboard to see its final delivery status.

For a real integration, replace localhost with an address the source application can reach. The destination URL must also be reachable from the HookFlow worker.

## API overview

Interactive API documentation, including available requests and responses, is at [http://localhost:8000/docs](http://localhost:8000/docs) while the app is running. The API supports health checks, endpoint management, event submission and monitoring, manual retries, and receiver simulation. You can also import the HookFlow collection from the Postman folder into Postman.

## Run the tests

The backend tests use an isolated SQLite database and mock outgoing HTTP requests; they do not require Docker services to be running. The maintained test suite has passed **40 tests**.

The dashboard can also be built separately using the frontend's npm scripts.

## Project layout

- **Backend application:** API routes, configuration, database models, request validation, delivery services, and background tasks.
- **Backend tests:** Pytest coverage for API and delivery behavior.
- **Frontend:** Shared interface components, dashboard pages, API connection, and styles.
- **Postman:** Collection of API requests for manual testing.
- **Docker Compose:** Configuration for running the application services together.

## Security and project scope

This is a local-development and portfolio project, not a production-ready public service. Incoming source requests do not currently require authentication. Rate limiting, destination URL restrictions, and production deployment configuration are not included. Do not expose the API publicly without adding appropriate security controls.

Outgoing requests include an HMAC-SHA256 signature. Configure each destination with the matching secret if it needs to verify that signature. Never use the development secrets or default database credentials for a public deployment.

The built-in receiver's simulation settings and received-request logs are held in memory and reset when the API restarts. Event records and delivery attempts are stored in PostgreSQL.
