# OmniMove Super-App

![Java 21](https://img.shields.io/badge/Java-21%20LTS-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?logo=springboot&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostgreSQL%20%2B%20PostGIS-16%20%2F%203.4-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7.2-DC382D?logo=redis&logoColor=white)
![Redpanda](https://img.shields.io/badge/Redpanda-Kafka%20API-E2401B)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

A unified hyperlocal **Ride-Hailing + Parcel Logistics + Food Delivery** backend and demo platform running on a shared driver fleet, built with Java 21, Spring Boot, microservices, and free-tier cloud/CI tooling.

## Architecture Overview

```mermaid
flowchart TD
    C["Customer / Driver / Merchant<br/>(React.js + Leaflet)"] --> GW["api-gateway :8080<br/>(Spring Cloud Gateway, JWT, Rate Limit)"]
    C -.->|"WebSocket GPS pings"| LD["location-dispatch-service :8081<br/>(Uber H3, Redis GEO, Lua Lock)"]
    GW --> LD
    GW --> BP["booking-payment-service :8082<br/>(Ride / Parcel / Food Saga, Outbox, Ledger)"]
    LD <--> R[("Redis 7.2<br/>GEO + Atomic Lua Locks")]
    BP <--> PG[("PostgreSQL 16 + PostGIS 3.4<br/>dispatch / booking / payment schemas")]
    LD -->|"driver.location.events"| K[["Redpanda (Kafka API) :19092"]]
    BP -->|"booking.events (Outbox)"| K
    K --> N["notification-service :8083<br/>(Retry + Dead Letter Topic)"]
    GW -.->|"OTLP traces"| J["Jaeger :16686"]
    LD -.->|"OTLP traces"| J
    BP -.->|"OTLP traces"| J
    N -.->|"OTLP traces"| J
```

## Services & Local Ports

| Component | Port | Purpose |
| :--- | :--- | :--- |
| `api-gateway` | `8080` | Routing, JWT auth, RBAC, Redis rate limiting |
| `location-dispatch-service` | `8081` | WebSocket GPS ingestion, Uber H3, Redis GEO & Lua locks |
| `booking-payment-service` | `8082` | Unified bookings, Saga/Outbox, Double-Entry Ledger |
| `notification-service` | `8083` | Kafka consumer, retries, Dead Letter Topic (`notification.dlt`) |
| PostgreSQL 16 + PostGIS 3.4 | `5432` | Schemas: `dispatch_schema`, `booking_schema`, `payment_schema` |
| Redis 7.2 | `6379` | Driver coordinates, distributed locks, rate limits |
| Redpanda (Kafka API) | `19092` | Event streaming broker (`localhost:19092`) |
| Redpanda Console UI | `8090` | Visual topic, message, and consumer-lag inspector |
| Jaeger Tracing UI | `16686` | Distributed tracing UI (OTLP gRPC `4317`, HTTP `4318`) |

## Quick Start (Local / GitHub Codespaces)

```bash
docker compose up -d
docker compose ps
```

Verify infrastructure health:

```bash
docker exec omnimove-postgres psql -U omnimove -d omnimove_db -c "SELECT PostGIS_Version();" -c "\dn"
docker exec omnimove-redis redis-cli ping
docker exec omnimove-redpanda rpk cluster health
```

## Project Roadmap

- [x] Phase 1: Monorepo, `docker-compose.yml` (PostGIS, Redis, Redpanda, Jaeger), HLD
- [ ] Phase 2: `location-dispatch-service` (WebSockets, Uber H3, Redis Lua locks, CI/CD + Trivy)
- [ ] Phase 3: `booking-payment-service`, `notification-service`, `api-gateway`, OpenTelemetry tracing
- [ ] Phase 4: React.js + Leaflet Customer, Driver Simulator & Ops/Ledger UI (Vercel)
- [ ] Phase 5: Free-tier cloud deployment, demo video & ADRs
