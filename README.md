# TicketHell

TicketHell is a full-stack event ticketing project focused on high-demand event sales, with queue-based admission, temporary ticket holds, and live availability updates.

> Source code is not included in this public repository. This repo documents the architecture, service responsibilities, and engineering decisions from the original private project.

---

## Overview

TicketHell models the core technical problems behind a modern ticketing platform:

- showing event inventory
- admitting buyers into high-demand sales fairly
- preventing double-booking while users select tickets
- pushing live availability changes back to connected clients

The project is structured as a multi-service system rather than a single CRUD app. Durable ticketing data is stored in PostgreSQL, volatile sale state is managed in Redis, and inventory and queue events flow through Kafka to the realtime gateway, which pushes live availability and queue updates to buyers over WebSockets.

---

## Key Features

- Event discovery and event-detail pages for browsing upcoming sales and ticket availability
- Authenticated user flow using Zitadel OIDC and NextAuth
- Waiting rooms with queue-based admission for high-demand sales
- Live queue position updates and automatic admission into active sales
- Temporary reserved-seat and general admission holds with Redis TTL-based expiry
- Atomic hold, release, extension, and mark-as-sold operations for reserved-seat and GA inventory
- Kafka event stream for seat, GA, and queue changes
- WebSocket gateway for live availability and queue updates

---

## Tech Stack

### Frontend

- Next.js 16 App Router
- React 19
- TypeScript
- NextAuth v5
- Jest
- Playwright

### Backend API

- Spring Boot 4.0
- Java 25
- Spring MVC
- Spring GraphQL
- Spring Security
- Spring Validation
- Spring Actuator
- Spring Data JPA

### Queue, Hold, and Realtime Services

- Go 1.25
- chi HTTP router
- Sarama Kafka client
- Gorilla WebSocket

### Data / Storage

- PostgreSQL 17
- Flyway migrations
- Redis 8.2
- Redis Lua scripts for atomic state transitions
- Apache Kafka in KRaft mode for local development

### Infrastructure / Deployment

- Docker
- Docker Compose
- Per-service Dockerfiles
- GitHub Actions CI
- AWS ECS/RDS-oriented deployment design

### Observability

- OpenTelemetry for distributed tracing
- OpenTelemetry Collector for local trace ingestion
- Grafana Tempo for trace storage/search
- Grafana for trace exploration

---

## Architecture

### High-level service architecture

```mermaid
flowchart LR
  user([User])

  subgraph TicketHell[TicketHell Local Dev Stack]
    web[Web App<br/>Next.js]
    api[Core API<br/>Spring Boot]
    hold[Hold / Queue API<br/>Go]
    orch[Queue Orchestrator Worker<br/>Go]
    rt[Realtime Gateway<br/>Go]
    otel[OpenTelemetry Collector]
    tempo[(Grafana Tempo)]
    grafana[Grafana]

    zit[Zitadel<br/>OIDC]
    pg[(Postgres<br/>App data DB + Zitadel DB)]
    r[(Redis)]
    k[(Kafka)]
  end

  user -->|Browse events, sign in, join sale queues, select tickets| web

  web -->|OIDC sign-in| zit
  web -->|Load event/sale data; submit queue and hold requests| api

  api -->|Durable event + inventory data| pg
  api -->|Queue entry, sale admission, hold/release operations| hold
  api -->|Sale-key cache + GA release coordination| r
  api -->|Verify JWTs via JWKS| zit

  hold -->|Queue state, sessions, seat/GA holds, GA counters, TTLs| r
  hold -->|Publish availability + hold events| k

  orch -->|Advance queue phases + admit users| r
  orch -->|Publish queue progress events| k

  k -->|Availability + queue events| rt
  rt -->|Push live availability + queue updates over WebSocket| web

  zit --> pg
  
  web -->|OTLP traces| otel
  api -->|OTLP traces| otel
  hold -->|OTLP traces| otel
  orch -->|OTLP traces| otel
  otel --> tempo
  grafana --> tempo
```

---

## Service Responsibilities

### Web App

The Next.js application renders event discovery and event-detail pages, manages browser authentication through NextAuth and Zitadel, and keeps sensitive API and auth configuration server-side.

It also receives realtime event updates so buyers can see inventory changes without refreshing the page.

### Spring API

The Spring API manages durable ticketing data and provides event, venue, seat availability, sale window, sales channel, and GA release data to the web app.

It validates buyer context, checks sale keys, resolves sales-channel availability, and coordinates with the hold/queue service before returning availability to the UI.

It exposes REST endpoints for transactional hold/queue workflows and GraphQL queries for event discovery, event detail, venue data, and event metadata.

The API also uses Redis to cache sale-window metadata, share event sale keys with the hold/queue service, and coordinate GA release processing.

### Hold / Queue Service

The Go hold/queue service manages short-lived sale state in Redis, including sale sessions, queue joins, queue admissions, reserved-seat holds, GA holds, seat hold extensions, hold releases, and mark-sold operations.

Redis Lua scripts are used to keep high-contention inventory and queue updates atomic.

### Queue Orchestrator

The queue orchestrator worker advances sale state and admits buyers from Redis-backed queues. It supports lobby and sale phases, controlled admission, and explicit queue state changes.

### Realtime Gateway

The Go realtime gateway consumes Kafka hold and queue topics and pushes relevant updates to WebSocket clients. Clients can subscribe to a specific event so they only receive relevant availability and queue updates.

### Identity Provider

Zitadel provides OIDC identity, project roles, and service-user credentials. The web app uses browser-facing auth flows, while the backend API receives only the user context it needs to enforce access rules.

### Data Stores

#### PostgreSQL

PostgreSQL stores durable ticketing data, such as:
- events
- venues
- organizers
- seat maps
- sale windows
- sales channels
- reserved-seat metadata
- GA inventory/capacity records
- inventory release schedules

In local development, Zitadel also uses PostgreSQL for its own identity store. Authentication still goes through Zitadel/OIDC rather than app-owned user tables.

#### Redis
Redis stores short-lived coordination state, such as:
- sale-window metadata
- sale-key mappings
- active sale sessions
- active ticket holds
- GA availability counters
- GA release locks and idempotency markers
- queue state
- queue admissions

#### Kafka
Kafka carries seat, GA, and queue events to the realtime gateway, which pushes them to browser clients over WebSockets.

---

## Core Workflow

The main ticketing flow is:

```text
1. A buyer opens an event page and the web app loads event, sales, and availability data.
2. The buyer signs in through Zitadel, with browser authentication handled through the web app.
3. The buyer joins a sale queue using a sale key tied to an active or upcoming sale window.
4. The hold/queue service places the buyer into the correct queue phase and returns position/state.
5. The queue orchestrator admits buyers as capacity allows.
6. The admitted buyer enters the sale, consuming admission and creating a short-lived hold session.
7. The buyer places temporary holds on reserved seats or a quantity of general admission tickets.
8. The hold service atomically updates Redis, applies TTLs, and publishes hold events to Kafka.
9. The realtime gateway pushes updates to clients viewing the same event.
```
> Note: The hold service includes mark-sold operations intended for integration with a checkout/order flow.

---

## Project Status

### Implemented in the private project

- Next.js frontend, Spring Boot API, Go hold/queue service, queue orchestrator, and realtime gateway.
- Per-service Dockerfiles and environment-driven configuration so service images can run locally or in AWS-style container environments.
- Local Docker Compose stack for Postgres, Redis, Kafka, Zitadel, hold/queue, and realtime services.
- Automated tests across Java, Go, and Next.js services.
- GitHub Actions CI with Docker build validation.
- Local observability stack with OpenTelemetry Collector, Grafana Tempo, and Grafana for distributed trace inspection.
- Distributed tracing across the web app, Spring API, Go hold/queue service, and queue orchestrator for key ticket hold and queue flows.
- Previous AWS deployment work for frontend, backend API, and hold/queue services.

### Current deployment status

- The live AWS deployment is no longer active.

### Known limitations

- Cart, payment, order completion, and ticket issuance flows are not fully implemented.
- Admin operations exist through backend routes and scripts, but a dedicated organizer portal is not implemented.

---

## Key Engineering Decisions

### Separate durable catalog and inventory data from volatile sale state

PostgreSQL is used for durable event, venue, sales-window, sales-channel, seating, offer, pricing, and GA inventory metadata.

Redis is used for short-lived queue, session, admission, and seat/GA hold state because this data changes quickly, needs TTL expiry, and should not require long-lived database locks during high-demand sale periods.

### Put hold and queue logic behind a dedicated service

Seat holds, GA counters, queue joins, admissions, and expiry behavior are isolated in a Go service.

This keeps high-contention Redis operations close together, makes atomic Lua scripts easier to reason about, and avoids mixing volatile sale state with the catalog API.

### Use event streaming for realtime availability and queue updates

The hold service publishes availability-changing events to Kafka, while the queue orchestrator publishes queue state and progress events.

The realtime gateway consumes those events and pushes relevant updates over WebSockets, so the browser can update when seats or GA inventory are held, released, or expire, or when queue positions change.

### Use a BFF boundary for browser auth

The web app owns browser authentication and keeps provider secrets server-side.

The backend API authorizes BFF calls with Zitadel read/write service scopes and receives a short-lived signed user-context token, rather than trusting raw client-supplied identity.

### Design around high-contention sale behavior

The project focuses on the parts of ticketing systems where correctness, fairness and coordination matter most: queue admission, temporary holds, expiry, live availability, and preventing conflicting claims on the same inventory.

### Run queue admission as a background worker

Queue phase changes and batch admissions run in a separate Go worker instead of inside request handlers.

This keeps user-facing queue and hold requests responsive while admission policy can run continuously against Redis-backed queue state.

---

## Future Improvements

- Complete cart, checkout, payment, order, and ticket issuance flows.
- Implement batched availability updates for high-traffic sale pages to reduce realtime message volume and avoid excessive UI updates.
- Create an organizer portal for event and sale management.
- Recreate the AWS staging environment using Terraform, redeploy the services, and rerun k6 load tests against the deployed services.
- Expand observability with trace metrics, service graphs, dashboards, alerting, and Tempo metrics-generator support.

