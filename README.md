# Tamagotchi Go — PAD, Team 12

Tamagotchi Go is a microservice backend where independently developed pet-care apps share users, creatures, battles, guilds and raids. Each app (a **package**) can define its own care statistics; global services provide interoperability without forcing all packages to use the same hunger/happiness model.

It runs as eight domain services (Go and TypeScript / NestJS) behind a Python **API Gateway** and **Message Broker**, with **Service Discovery**, a replicated **Patroni** database cluster, a sharded **Redis** cache, a **data warehouse** with an ETL service, and a monitoring stack. Every image is published on Docker Hub, and one [docker-compose.yml](docker-compose.yml) starts the whole system: see [Running it](#running-it).

This page describes the system as it runs now. What each lab delivered is in the [lab history](docs/lab-history.md).

## Contents

- [Team and service boundaries](#team-and-service-boundaries)
- [Architecture](#architecture)
- [Technologies and trade-offs](#technologies-and-trade-offs)
- [Running it](#running-it)
- [Images](#images)
- [Verifying](#verifying)
- [Operations](#operations)
- [Communication contract](#communication-contract)
- [Game rules and cross-service operations](#game-rules-and-cross-service-operations)
- [Data layer: replication, cache, warehouse and sagas](#data-layer-replication-cache-warehouse-and-sagas)
- [Contribution workflow](#contribution-workflow)
- [Lab history](#lab-history)

## Team and service boundaries

| Owner | Service | Sole responsibility / authoritative data | Does not own |
| --- | --- | --- | --- |
| Sava | **Battle** | PvP challenges/matches, immutable combat snapshots, battle turns, HP, actions, outcome and settlement progress | Persistent pet ownership/XP, wallets, package stat definitions |
| Sava | **Tamagotchi** | Pet identity, owner, originating package, six combat types, XP/level, sprites, package-specific care values, active pet selections and activity locks | Wallets, battle turns, package stat definitions |
| Vica | **Guild** | Guilds, membership, leader/officer/member roles, invitations, channels and persistent real-time chat | User identities/friendships, raid execution |
| Vica | **Notification** | Device registrations, notification inbox and Firebase delivery attempts/preferences | Business decisions about battle winners, friendships or guild membership |
| Mădălina | **User Management** | Accounts/authentication, profiles, directional enemy markers, friendships, global wallets and per-package local wallets, wallet operation ledger | Package registration authority, pet data, combat |
| Mădălina | **Map** | Latest non-stale location per user, proximity-pair state and nearby-user queries | Friendships, battle creation, notification delivery |
| Sabina | **Monster Raid** | Running raid instances, guild eligibility snapshot, participants, shared monster HP, accepted attacks, timers, reward settlement | Raid definitions/schedule, wallets, persistent pet progression |
| Sabina | **Package Registry** | Package metadata, developer/moderator membership, user-package registrations, versioned care-stat definitions, admin raid definitions and scheduling | User authentication/friendships, live pet values, running raid HP |

**Boundary decisions:** Package Registry is authoritative for user-package registrations; User Management can expose a read projection. Guild checks user identities and friendships through User Management and package eligibility through Package Registry. This resolves the topic's overlapping references to registration/identity. Local currency is recorded by User Management in separate package wallets; package-specific earning rules remain under that package's trusted backend. No client may directly award money or XP.

The platform around the eight services is Mădălina's:

| Component | Responsibility |
| --- | --- |
| **API Gateway** | The single REST entry point: JWT checks, routing to the broker, response and token cache, log download |
| **Message Broker** | Queues from the gateway to the services, calls between services, topics, dead letters, load balancing, circuit breakers, saga coordination |
| **Service Discovery** | Registry of the running replicas, health and load polls, alerts |
| **Database cluster, cache** | Patroni cluster behind the router `postgres`; three Redis nodes |
| **ETL service and data warehouse** | Copies every database into a star schema |
| **Monitoring** | Prometheus, Loki, Alloy and Grafana |

## Architecture

Since Lab 4 the **API Gateway** is still the single entry point for clients, but it no longer calls the services itself: it hands every request to the **Message Broker**, naming the service that owns the path. The broker queues it for that service, picks the least-loaded replica and reroutes failed attempts. Services call each other through the broker too (HTTP on the `/internal/...` paths or gRPC `Broker.Call`), and fire events on **topics** without knowing who listens. Every replica registers with **Service Discovery** (its gRPC port and the topics it subscribes to), which the broker reads. Guild's chat WebSocket remains the one direct connection.

Since Lab 5:

- **Databases:** the services' databases live on a **Patroni cluster** (one leader, two streaming replicas, the leader lock in etcd). They reach it through the router `postgres`, which always forwards to the current leader.
- **Cache:** the gateway and the broker share a **cache of three Redis nodes**, sharded by consistent hashing.
- **Warehouse:** an **ETL service** copies every database, from a replica, into a **data warehouse** that Grafana reads.
- **Account deletion:** a **saga** the broker coordinates.

```mermaid
flowchart LR
    C["Clients<br/>package apps, Postman"]
    GW["API Gateway · Python · :8080<br/>JWT check via JWKS · 5 s timeout<br/>50 concurrent tasks · no /internal routes<br/>admin log download · response cache"]
    MB["Message Broker · Python<br/>:8090 HTTP · :50051 gRPC · thread per request<br/>queue per service · topics<br/>least-loaded routing · breaker per replica<br/>saga coordinator"]
    BD[("broker-data · SQLite<br/>durable queues, dead letters, sagas")]
    SD["Service Discovery · Python · :8089<br/>registry (grpc_port, topics)<br/>/status polls"]
    AL["Telegram · Discord<br/>alerts"]
    WS["guild-ws · socat · :8083<br/>Guild chat WebSocket, direct"]
    CA[("Cache · Redis × 3<br/>consistent hashing, 160 vnodes<br/>answers · tokens · lookups")]

    subgraph SVC["Services · 2 replicas each · Docker network only"]
        GOS["Go<br/>Battle :8081 · Tamagotchi :8082<br/>Guild :8083 · Notification :8084"]
        NEST["NestJS + Prisma<br/>User Management :8085 (gRPC :9085)<br/>Map :8086 (gRPC :9086)<br/>Monster Raid :8087 · Package Registry :8088"]
    end

    RT["postgres · HAProxy router<br/>:5432 → leader · :5433 → replicas"]
    subgraph CL["Database cluster · Patroni"]
        PG[("pg-1 · pg-2 · pg-3<br/>Postgres 16 + PostGIS<br/>1 leader + 2 replicas (1 synchronous)<br/>one database per service")]
        ET["etcd<br/>leader lock"]
    end
    ETL["ETL service · Python · :8091<br/>every 60 s"]
    DW[("Data warehouse<br/>Postgres · star schema dw")]
    MON["Monitoring<br/>Prometheus :9090 · Loki :3100<br/>Alloy (container logs) · Grafana :3000"]
    F["Firebase Cloud Messaging"]

    C -->|"① REST + Bearer JWT"| GW
    GW -->|"② queue of the service<br/>/v1/queues/{service}/…<br/>X-Auth-*, X-Gateway-Secret"| MB
    MB -->|"③ least-loaded replica<br/>HTTP · gRPC ServiceEndpoint<br/>saga steps"| SVC
    SVC -->|"④ calls: gRPC Broker.Call or<br/>HTTP /internal/… + service token<br/>⑤ events: Publish(topic)"| MB
    MB --- BD
    GW -.->|"cached GETs, tokens"| CA
    MB -.->|"user lookups, gen:*, revocations"| CA
    MB -.->|"replicas, topics · evictions"| SD
    SVC -.->|"register, heartbeat · /status polled"| SD
    SD -.-> AL
    C <==>|"⑥ chat socket, URL<br/>negotiated by the gateway"| WS
    WS <==> SVC
    SVC -->|"own database"| RT
    RT --> PG
    PG -.- ET
    ETL -->|"5433, read-only"| RT
    ETL -->|"load"| DW
    SVC -->|"Notification push (mocked)"| F
    MON -.->|"scrape /metrics · collect logs"| MB
    MON -.-> SD
    MON -.->|"Patroni, ETL metrics"| PG
    MON -.->|"SQL panels"| DW
    GW -.->|"log download"| MON
```

**Request flow, a service-to-service call over gRPC, and a topic event:**

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant GW as Gateway :8080
    participant MB as Message Broker
    participant M as Map replica
    participant UM as User Management replica

    C->>GW: GET /api/v1/map/users + Bearer JWT
    GW->>GW: validate JWT (JWKS), drop Authorization
    GW->>MB: GET /v1/queues/map/api/v1/map/users<br/>X-Auth-User-Id, X-Gateway-Secret
    MB->>MB: queue of map · least-loaded replica · breaker closed
    MB->>M: GET /api/v1/map/users
    M->>MB: gRPC Broker.Call(user-management, GET /internal/v1/users/{id}/relationships) + service token
    MB->>UM: gRPC ServiceEndpoint.Handle · X-Service-Name: map
    UM-->>MB: 200 friend_ids, enemy_ids
    MB-->>M: CallReply 200
    M-->>MB: 200 users
    MB-->>GW: 200 + X-Upstream-Instance
    GW-->>C: 200
    Note over UM,MB: later, a friendship is removed
    UM->>MB: gRPC Publish(friend.removed) from its outbox
    MB->>MB: store durably for every subscriber (Map)
    MB->>M: gRPC ServiceEndpoint.Deliver (one Map replica)
    M-->>MB: OK, pair re-armed (or INVALID_ARGUMENT: dead-letter channel)
```

**System map: every container and how they talk.** Each service's two replicas are drawn as one box. The arrows are real traffic, taken from `docker-compose.yml`, this contract and the message broker's logs of 13 November 2026; the Lab 5 components (the cache, the database router, the Patroni cluster and etcd, the ETL service and the warehouse) were added on 26 November 2026 by [docs/diagrams/lab5_system_map.py](docs/diagrams/lab5_system_map.py).

![System map of Tamagotchi Go: clients reach the API Gateway, which hands every request to the Message Broker; the broker routes to the 8 services, which call each other and exchange events through it; the gateway and the broker share a three-node cache; the services reach their databases on a Patroni cluster through the router postgres; the ETL service loads the data warehouse; Service Discovery and the monitoring stack sit around them](docs/diagrams/system-map.svg)

<details>
<summary>The same map, one kind of traffic at a time</summary>

**A user request.** The client calls the gateway, which puts the request in the broker's queue for the service that owns the path. The broker hands it to the least-loaded replica and reroutes it to the other replica if an attempt fails. Guild's chat socket is the one direct connection.

![A user request: client, API Gateway, the broker's queue of the service, the least-loaded replica](docs/diagrams/system-map-request.svg)

**Calls between services (gRPC).** Each arrow goes from caller to callee. Physically every call goes caller → broker (`Broker.Call`) → callee (`ServiceEndpoint.Handle`).

![gRPC calls between services, all through the message broker](docs/diagrams/system-map-grpc.svg)

**Events (topics).** Each arrow goes from publisher to subscriber and is labelled with the topic. The broker stores an event in `broker-data` before it delivers it, at least once.

![Topic events from publishers to subscribers, stored by the broker before delivery](docs/diagrams/system-map-events.svg)

**Discovery and alerts.** Every replica registers and sends a heartbeat every 5 s, and Service Discovery polls each `/status`. The broker reads replicas and topics from it and evicts broken replicas. Alerts go to Telegram and Discord.

![Service Discovery: registration, heartbeats, status polls, evictions and alerts](docs/diagrams/system-map-discovery.svg)

**Data and monitoring.** Each service has its own database on the Patroni cluster. Prometheus scrapes the broker, the gateway, Service Discovery, the Patroni nodes and the ETL service. Alloy ships every container's logs to Loki, and Grafana shows them, the metrics and the warehouse.

![Data and monitoring: the database cluster, the broker's SQLite store, the warehouse, Prometheus, Loki, Alloy and Grafana](docs/diagrams/system-map-monitoring.svg)

**The cache (Lab 5).** The gateway caches common GETs and verified tokens, and the broker caches user lookups between services. Both place every key on one of three Redis nodes by consistent hashing.

![The sharded cache: the API Gateway and the Message Broker use three Redis nodes](docs/diagrams/system-map-cache.svg)

**Replication and the warehouse (Lab 5).** The services connect to `postgres`, a router to the Patroni cluster's leader; two replicas stream every change and etcd holds the leader lock. The ETL service reads every database from a replica and loads the warehouse, which Grafana reads.

![Replication and the warehouse: the router, the Patroni cluster and etcd, the ETL service and the data warehouse](docs/diagrams/system-map-replication.svg)

</details>

An interactive version is in [`docs/diagrams/system-map.html`](docs/diagrams/system-map.html). Open it in a browser after cloning: click a container to see its details and connections, or switch between the views.

- **Databases:** every service has its **own PostgreSQL database and credentials** (PostGIS for Map). Tables and credentials stay isolated; services never read another service's database. Since Lab 5 the server is a three-node Patroni cluster behind the router `postgres`; only the ETL service reads every database, from a replica, as the read-only `etl_reader`.
- **Not drawn as separate arrows:** the gateway reads User Management's JWKS to verify tokens (through the broker's `user-management` queue), and Monster Raid's live HP (SSE) is streamed through the gateway and the broker like any other response.
- **Ports:** only the gateway's 8080 is published for REST, plus Guild's 8083 for the direct WebSocket. All other service ports are `expose:` only. For the demo, the broker (8090, and gRPC on 50051), Service Discovery (8089), Prometheus (9090), Loki (3100) and Grafana (3000) are published too, and since Lab 5 the database router (5432 leader, 5433 replicas, 7000 status page, 8008 Patroni API), the warehouse (5434) and the ETL service (8091).
- **Header trust:**
  - The gateway strips every client-supplied `Authorization`, `X-Auth-*`, `X-Service-*` and `X-Gateway-*` header, and injects its own plus `X-Gateway-Secret`.
  - Services trust identity headers only next to that secret, so a forged `X-Auth-User-Id` sent straight to Guild's public port is rejected.
- **Task controls:** the gateway and every service bound each task to 5 s (`504 TASK_TIMEOUT`) and 50 concurrent tasks (`503 TOO_MANY_CONCURRENT_TASKS`, `Retry-After`).

Every service-to-service call goes through the message broker (gRPC `Broker.Call`, or HTTP on the same `/internal/...` paths), and events are broker topics ([Lab 4 conventions](docs/lab-4-conventions.md), section 6).

| Caller / producer | Receiver | Purpose | How |
| --- | --- | --- | --- |
| Clients | All public service APIs | REST commands and queries; user JWT | Gateway → the broker queue of the service |
| Clients | Guild | WebSocket chat; REST history and tickets | Ticket and negotiation through the gateway, socket direct |
| Clients | Monster Raid | Live raid HP (SSE) | Streamed through the gateway and the broker |
| Map | User Management | Filter friends/enemies and unrelated proximity candidates | Broker, gRPC `Broker.Call` |
| User Management | Package Registry | Verify local-wallet registration and pinned raid reward rules | Broker, gRPC `Broker.Call` |
| Package Registry | User Management, Guild | Validate developer identity and scheduled raid target guild | Broker, gRPC `Broker.Call` |
| Notification | Guild | Resolve the recipient set for raid-start notifications | Broker, gRPC `Broker.Call` |
| Guild | User Management, Package Registry | Verify invitee identity, accepted friendship and shared package | Broker, gRPC `Broker.Call` |
| Guild | Notification | `GuildInvited` | Broker topic `guild.invited`, from Guild's outbox |
| Tamagotchi | Package Registry | Verify registration; retrieve immutable care rules and sprite configuration | Broker, gRPC `Broker.Call` |
| Battle | Tamagotchi, Package Registry, User Management | Reserve pets, snapshot stats/rules, settle pet XP/transfer and global currency | Broker, gRPC `Broker.Call` |
| Monster Raid | Guild, Tamagotchi, Package Registry, User Management | Check membership, reserve primary pets, read rules, settle rewards | Broker, gRPC `Broker.Call` |
| Package Registry | Monster Raid | Activate/cancel a scheduled raid using a versioned definition | Broker topics `raid.activation-requested` and `raid.cancellation-requested` |
| User Management, Map | Any subscriber | `user.registered`, `friend.*`, `enemy.*`, `users.nearby` | Broker topics, durable, at least once (Map subscribes to `friend.removed`, `enemy.unmarked`) |
| Battle | Tamagotchi | Record the result of a finished battle | Broker topic `battle.finished` |
| User Management, Map, Guild, Monster Raid | Notification | Persist and deliver targeted user notifications | Broker topics `friend.requested`, `users.nearby`, `guild.invited`, `raid.started`, `raid.finished` |
| Message Broker | User Management, Map | Steps of the [account-deletion saga](#account-deletion-saga) | Broker calls `/internal/v1/sagas/...` on the services |

Push notifications are mocked: Notification logs them, and nothing reaches Firebase. The system map and its views still draw Firebase Cloud Messaging as the intended target.

## Technologies and trade-offs

| Component | Language / technology | Storage | Transports |
| --- | --- | --- | --- |
| Battle, Tamagotchi | Go | PostgreSQL | REST/JSON; gRPC and topics through the Message Broker |
| Guild, Notification | Go | PostgreSQL | REST/JSON; gRPC and topics through the Message Broker; Guild WebSockets; Notification push (Firebase, mocked) |
| User Management, Map | TypeScript / NestJS | PostgreSQL; PostGIS extension for Map; Prisma ORM | REST/JSON; gRPC and topics through the Message Broker; Map SSE |
| Monster Raid, Package Registry | TypeScript / NestJS | PostgreSQL; Prisma ORM | REST/JSON; gRPC and topics through the Message Broker; Monster Raid SSE |
| API Gateway | Python | none of its own; answers and verified tokens cached in Redis | REST/JSON in and out, JWT (RS256 via JWKS), SSE pass-through, WebSocket negotiation |
| Message Broker | Python | SQLite (durable events, dead letters, sagas) | HTTP and gRPC |
| Service Discovery | Python | in memory | HTTP |
| ETL service | Python | reads the service databases, writes the warehouse | HTTP |
| Database cluster | PostgreSQL 16 + PostGIS, Patroni, etcd, HAProxy | one volume per node | PostgreSQL protocol, streaming replication |
| Cache | Redis 7.4, three nodes | memory only | Redis protocol |
| Data warehouse | PostgreSQL 16 | star schema `dw` | PostgreSQL protocol |
| Monitoring | Prometheus, Loki, Alloy, Grafana | see [Data volumes](#data-volumes) | HTTP |

- **TypeScript / NestJS:** typed DTOs, validation and modules fit accounts, maps, raids and package configuration. Prisma simplifies PostgreSQL access across the four NestJS services. It needs more initial structure than a minimal HTTP library; runtime validation is still necessary because TypeScript types disappear at runtime.
- **Go:** single static binary, low memory/startup time and goroutines fit turn-based battle validation, concurrent pet reservation/settlement, guild chat fan-out and notification delivery. Explicit error handling and `database/sql` keep settlement logic auditable. Trade-off is more boilerplate than NestJS modules and a less batteries-included WebSocket/Firebase ecosystem, handled here with explicit reconnect/history and delivery-retry logic. Using exactly these two languages (Go + TypeScript, four services each) satisfies the course requirement against tooling overhead. The platform components (gateway, broker, Service Discovery, ETL service) are Python.
- **PostgreSQL:** transactions, unique constraints and row locking protect wallets, pet ownership and concurrent turns. Tamagotchi uses JSONB for different packages' care values, validated against Registry definitions. One database per service simplifies tooling. The server is a Patroni cluster (one leader, two replicas), so a database node can fail; the single etcd, the single router and the one Docker host are still shared points of failure.
- **PostGIS:** indexed geographic distance queries avoid scanning every location. This adds an extension to operate. The six-metre proximity threshold is a gameplay approximation, not a promise of GPS precision.
- **REST / JSON:** inspectable payloads, easy support in both stacks (Go and TypeScript) and immediate responses for turns and reads. More verbose than Protobuf; calls between services therefore use gRPC through the broker. They need bounded timeouts and cannot provide a distributed database transaction.
- **Our own Message Broker (Python) with topics:** one place for queues, load balancing, circuit breakers, durable events and sagas; publishers do not know who listens. It is one more component to run and, with a single instance, a single point of failure. Delivery is at least once, so consumers must handle duplicates. Critical reward settlement uses explicit idempotent APIs and a persisted coordinator rather than assuming event delivery is exactly once.
- **WebSockets and SSE:** required real-time guild chat without polling over a WebSocket. Requires reconnect/history recovery and membership rechecks. Battles use REST commands/polling; raid HP and nearby users are streamed with server-sent events.
- **Firebase Cloud Messaging:** fulfills the topic's push requirement. The running stack uses a logging mock, so it needs no Firebase project. Real delivery requires a Firebase project, server credentials, client registration/permission and platform configuration (HTTPS and a service worker for web). A successful Firebase send is not proof that a user saw the message; the Notification inbox is durable.

## Running it

### Requirements

- **Docker:** Docker Desktop (macOS, or Windows with WSL 2) or Docker Engine with the Compose v2 plugin (`docker compose version`). No Go, database or access to the private repositories is needed. Node.js is needed only to run the Postman collections with Newman.
- **Memory:** the stack is 34 containers. A 3.8 GB Docker VM was already too small for the smaller Lab 4 stack, so give Docker more than that.
- **Internet:** for the first `docker compose up`, which pulls the images.
- **Free host ports:**

| Port | What |
| --- | --- |
| 8080 | API Gateway |
| 8083 | Guild chat WebSocket (`guild-ws`) |
| 8089 | Service Discovery |
| 8090, 50051 | Message Broker (HTTP, gRPC) |
| 8091 | ETL service |
| 5432 | Database router: the leader (change with `POSTGRES_HOST_PORT`) |
| 5433 | Database router: the replicas, read-only |
| 7000 | Database router status page |
| 8008 | Patroni API |
| 5434 | Data warehouse |
| 3000 | Grafana |
| 3100 | Loki |
| 9090 | Prometheus |

All other service ports stay inside the Docker network.

### Passwords and tokens

Copy `.env.example` to `.env` and replace every `change_me`. Use letters, digits and underscores only, because the values go into SQL and connection URLs unencoded. `.env` is git-ignored.

| Variables | Needed |
| --- | --- |
| `POSTGRES_PASSWORD`, `REPLICATION_PASSWORD`, `PATRONI_API_PASSWORD` | Required: the database cluster |
| `BATTLE_DB_PASSWORD`, `TAMAGOTCHI_DB_PASSWORD`, `GUILD_DB_PASSWORD`, `NOTIFICATION_DB_PASSWORD`, `USER_MANAGEMENT_DB_PASSWORD`, `MAP_DB_PASSWORD`, `RAID_DB_PASSWORD`, `REGISTRY_DB_PASSWORD` | Required: one database user per service |
| `ETL_DB_PASSWORD`, `WAREHOUSE_DB_PASSWORD`, `WAREHOUSE_READER_PASSWORD` | Required: the ETL service and the warehouse |
| `GATEWAY_SECRET`, `DISCOVERY_TOKEN` | Required: the header the services trust; writes to Service Discovery |
| `BATTLE_SERVICE_TOKEN`, `TAMAGOTCHI_SERVICE_TOKEN`, `GUILD_SERVICE_TOKEN`, `NOTIFICATION_SERVICE_TOKEN`, `USER_MANAGEMENT_SERVICE_TOKEN`, `MAP_SERVICE_TOKEN`, `RAID_SERVICE_TOKEN`, `REGISTRY_SERVICE_TOKEN` | Required: one token per service for calls between services |
| `BROKER_ADMIN_TOKEN`, `ETL_ADMIN_TOKEN` | Optional: empty disables the operator endpoints of the broker and the ETL service, which the Lab 4 and Lab 5 collections use |
| `GRAFANA_ADMIN_PASSWORD` | Optional: defaults to `admin` |
| `ALERT_DISCORD_WEBHOOK_URL`, `ALERT_TELEGRAM_BOT_TOKEN`, `ALERT_TELEGRAM_CHAT_ID` | Optional: empty means alerts are only logged |
| `POSTGRES_HOST_PORT`, `GATEWAY_ADMIN_USER_IDS` | Optional: the defaults in `.env.example` work |

### Start

```sh
git clone https://github.com/MadalinaDev/tamagotchi-go-team-12.git
cd tamagotchi-go-team-12
cp .env.example .env          # replace every change_me
docker compose up -d --wait   # pulls the images and starts everything
docker compose ps             # every service with a healthcheck shows (healthy)
```

- **Startup order:** etcd and the database nodes start first. The router `postgres` turns healthy once a leader accepts connections, and the services wait for it.
- **First start:** when the cluster is created, [`db/init/01-create-databases.sh`](db/init/01-create-databases.sh) creates the eight databases and their users and enables PostGIS in `map_db`, and [`db/ha/post-bootstrap.sh`](db/ha/post-bootstrap.sh) adds the read-only `etl_reader`. Database passwords are set only then.
- **Seeds:** each service applies its own migrations. Services with `SEED_ON_START=true` seed themselves only while their tables are empty; see [`db/seed.md`](db/seed.md) and [`db/seed/`](db/seed). The seeded accounts are `alice@example.com`, `bob@example.com`, `carol@example.com` and `admin@example.com`, all with the demo password `password123`.
- **More replicas:** `docker compose up -d --scale user-management-service=3`.

### Data volumes

| Volume | Holds |
| --- | --- |
| `pg1-data`, `pg2-data`, `pg3-data` | The database cluster's three nodes |
| `etcd-data` | Patroni's leader lock and settings |
| `warehouse-data` | The data warehouse |
| `broker-data` | The broker's events, dead letters and sagas |
| `alloy-data` | How far Alloy has read each container's logs |

`docker compose down` keeps them. `docker compose down -v` deletes them: the next start creates and seeds everything again. The cache is not persisted, and Prometheus, Loki and Grafana have no named volume.

### Apple Silicon

`tamagotchi-postgres-ha` and Vica's two images (Guild, Notification) are multi-arch and run natively. The other ten custom images are published for amd64 only; Compose pins them to `platform: linux/amd64`, and Docker Desktop runs them through emulation (Rosetta). This is slower to start but needs no action.

### Where the UIs are

| What | Where |
| --- | --- |
| API | <http://localhost:8080> (`GET /health`, `GET /status`) |
| Grafana | <http://localhost:3000>: viewing needs no login; `admin` / `GRAFANA_ADMIN_PASSWORD` to edit |
| Prometheus | <http://localhost:9090> |
| Database router status | <http://localhost:7000> |
| Database cluster members | <http://localhost:8008/cluster> |
| Registered replicas | <http://localhost:8089/v1/services> |
| Broker queues and topics | <http://localhost:8090/v1/queues>, <http://localhost:8090/v1/topics> |
| ETL status and runs | <http://localhost:8091/status>, <http://localhost:8091/v1/runs> |
| Data warehouse | `psql -h localhost -p 5434 -U warehouse warehouse` |
| System map | [`docs/diagrams/system-map.html`](docs/diagrams/system-map.html), opened in a browser after cloning |

## Images

The tags [docker-compose.yml](docker-compose.yml) runs. All are on public registries.

| Service | Owner | Image | Source |
| --- | --- | --- | --- |
| API Gateway | Mădălina | [`madalina060504/tamagotchi-gateway-service:0.6.0`](https://hub.docker.com/r/madalina060504/tamagotchi-gateway-service) | [MadalinaDev/gateway-service](https://github.com/MadalinaDev/gateway-service) |
| Message Broker | Mădălina | [`madalina060504/tamagotchi-message-broker:0.6.4`](https://hub.docker.com/r/madalina060504/tamagotchi-message-broker) | [MadalinaDev/message-broker](https://github.com/MadalinaDev/message-broker) |
| Service Discovery | Mădălina | [`madalina060504/tamagotchi-service-discovery:0.5.0`](https://hub.docker.com/r/madalina060504/tamagotchi-service-discovery) | [MadalinaDev/service-discovery](https://github.com/MadalinaDev/service-discovery) |
| User Management | Mădălina | [`madalina060504/tamagotchi-user-management-service:0.6.1`](https://hub.docker.com/r/madalina060504/tamagotchi-user-management-service) | [MadalinaDev/user-management-service](https://github.com/MadalinaDev/user-management-service) |
| Map | Mădălina | [`madalina060504/tamagotchi-map-service:0.6.1`](https://hub.docker.com/r/madalina060504/tamagotchi-map-service) | [MadalinaDev/map-service](https://github.com/MadalinaDev/map-service) |
| ETL service | Mădălina | [`madalina060504/tamagotchi-etl-service:0.6.0`](https://hub.docker.com/r/madalina060504/tamagotchi-etl-service) | [MadalinaDev/etl-service](https://github.com/MadalinaDev/etl-service) |
| Database nodes `pg-1..3` (Postgres + PostGIS + Patroni) | Mădălina | [`madalina060504/tamagotchi-postgres-ha:0.6.1`](https://hub.docker.com/r/madalina060504/tamagotchi-postgres-ha) | this repository, [db/ha](db/ha) |
| Battle | Sava | [`ekkusuu/tamagotchi-battle-service:0.6.1`](https://hub.docker.com/r/ekkusuu/tamagotchi-battle-service) | [Ekkusuu/battle-service](https://github.com/Ekkusuu/battle-service) |
| Tamagotchi | Sava | [`ekkusuu/tamagotchi-tamagotchi-service:0.6.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-tamagotchi-service) | [Ekkusuu/tamagotchi-service](https://github.com/Ekkusuu/tamagotchi-service) |
| Guild | Vica | [`nikvnln/tamagotchi-guild-service:0.6.1`](https://hub.docker.com/r/nikvnln/tamagotchi-guild-service) | [vikanicologlo/guild-service](https://github.com/vikanicologlo/guild-service) |
| Notification | Vica | [`nikvnln/tamagotchi-notification-service:0.6.0`](https://hub.docker.com/r/nikvnln/tamagotchi-notification-service) | [vikanicologlo/notification-service](https://github.com/vikanicologlo/notification-service) |
| Monster Raid | Sabina | [`sabinapopescu/tamagotchi-monster-raid-service:0.6.1`](https://hub.docker.com/r/sabinapopescu/tamagotchi-monster-raid-service) | [sabinapopescu/monster-raid-service](https://github.com/sabinapopescu/monster-raid-service) |
| Package Registry | Sabina | [`sabinapopescu/tamagotchi-package-registry-service:0.6.1`](https://hub.docker.com/r/sabinapopescu/tamagotchi-package-registry-service) | [sabinapopescu/package-registry-service](https://github.com/sabinapopescu/package-registry-service) |
| Database router `postgres` | — | [`haproxy:3.0.5-alpine`](https://hub.docker.com/_/haproxy) | upstream |
| `etcd` | — | [`quay.io/coreos/etcd:v3.5.17`](https://quay.io/repository/coreos/etcd) | upstream |
| Cache `cache-1..3` | — | [`redis:7.4.1-alpine`](https://hub.docker.com/_/redis) | upstream |
| Data warehouse | — | [`postgres:16.14-alpine`](https://hub.docker.com/_/postgres) | upstream |
| Prometheus | — | [`prom/prometheus:v2.55.1`](https://hub.docker.com/r/prom/prometheus) | upstream |
| Loki | — | [`grafana/loki:3.3.2`](https://hub.docker.com/r/grafana/loki) | upstream |
| Alloy | — | [`grafana/alloy:v1.5.1`](https://hub.docker.com/r/grafana/alloy) | upstream |
| Grafana | — | [`grafana/grafana:11.4.0`](https://hub.docker.com/r/grafana/grafana) | upstream |
| `guild-ws` | — | [`alpine/socat:1.8.1.3`](https://hub.docker.com/r/alpine/socat) | upstream |

## Verifying

With the stack running, run every collection in [`postman/`](postman/) with Newman from the repository root. The block needs a POSIX shell (on Windows, Git Bash or WSL). It loads `.env`, because the internal and operator requests need its tokens.

```sh
set -a; . ./.env; set +a
npx newman run postman/battle-service.postman_collection.json
npx newman run postman/tamagotchi-service.postman_collection.json
npx newman run postman/guild-service.postman_collection.json -e postman/local.postman_environment.json \
  --env-var service_token=$GUILD_SERVICE_TOKEN
npx newman run postman/notification-service.postman_collection.json -e postman/local.postman_environment.json \
  --env-var service_token=$NOTIFICATION_SERVICE_TOKEN
npx newman run postman/user-management-service.postman_collection.json \
  --env-var map_service_token=$MAP_SERVICE_TOKEN --env-var battle_service_token=$BATTLE_SERVICE_TOKEN
npx newman run postman/map-service.postman_collection.json
npx newman run postman/monster-raid-service.postman_collection.json --env-var service_token=$RAID_SERVICE_TOKEN
npx newman run postman/package-registry-service.postman_collection.json --env-var service_token=$REGISTRY_SERVICE_TOKEN
npx newman run postman/lab-4-broker.postman_collection.json \
  --env-var broker_admin_token=$BROKER_ADMIN_TOKEN --env-var map_service_token=$MAP_SERVICE_TOKEN
npx newman run postman/lab-5.postman_collection.json \
  --env-var etl_admin_token=$ETL_ADMIN_TOKEN --env-var broker_admin_token=$BROKER_ADMIN_TOKEN \
  --env-var map_service_token=$MAP_SERVICE_TOKEN
```

To use the Postman app instead, import a collection with [`postman/local.postman_environment.json`](postman/local.postman_environment.json), set its token variables to the values from `.env`, and run it top to bottom in the Collection Runner.

| Collection | Requests | Token variables, from `.env` |
| --- | --- | --- |
| battle-service | 14 | — |
| tamagotchi-service | 14 | — |
| guild-service | 42 | `service_token`: `GUILD_SERVICE_TOKEN` |
| notification-service | 15 | `service_token`: `NOTIFICATION_SERVICE_TOKEN` |
| user-management-service | 30 | `map_service_token`: `MAP_SERVICE_TOKEN`, `battle_service_token`: `BATTLE_SERVICE_TOKEN` |
| map-service | 12 | — |
| monster-raid-service | 31 | `service_token`: `RAID_SERVICE_TOKEN` |
| package-registry-service | 33 | `service_token`: `REGISTRY_SERVICE_TOKEN` |
| lab-4-broker | 27 | `broker_admin_token`: `BROKER_ADMIN_TOKEN`, `map_service_token`: `MAP_SERVICE_TOKEN` |
| lab-5 | 44 | `etl_admin_token`: `ETL_ADMIN_TOKEN`, `broker_admin_token`: `BROKER_ADMIN_TOKEN`, `map_service_token`: `MAP_SERVICE_TOKEN` |

Newman can report more requests than this: some collections also log in or poll from their scripts.

The [smoke workflow](.github/workflows/lab1-smoke.yml) starts the same stack in GitHub Actions, runs these ten collections and then crashes the database leader ([`failover.sh`](.github/smoke/failover.sh)).

## Operations

### Downloading the logs

`GET /api/v1/admin/logs` on the gateway downloads every container's logs from Loki. It is for admins only: a JWT with the `admin` role, for example the seeded admin's. Other users get `403`.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `since` | `1h` | `30s`, `15m`, `2h`, `1d` (at most 7 days) |
| `service` | all | e.g. `map`, `message-broker` |
| `level` | all | `DEBUG`, `INFO`, `WARN` or `ERROR` |
| `request_id` | — | One request across every service |
| `contains` | — | A text the line contains |
| `limit` | 5000 | The newest lines |
| `format` | `ndjson` | Or `text` |

The answer is a file (`Content-Disposition: attachment; filename="tamagotchi-logs-<time>.ndjson"`): every log line as written, in time order, each with the `container` it came from. If Loki does not answer, the gateway returns `503 LOGS_UNAVAILABLE` ([Lab 4 conventions](docs/lab-4-conventions.md), section 9.3).

```sh
# 1. log in as the seeded admin and copy access_token from the answer
curl -s -X POST http://localhost:8080/api/v1/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"admin@example.com","password":"password123"}'
# 2. the broker's warnings of the last hour, as text
curl -H "Authorization: Bearer <access_token>" \
  "http://localhost:8080/api/v1/admin/logs?since=1h&service=message-broker&level=WARN&format=text" \
  -o tamagotchi-logs.txt
```

### Grafana and Prometheus

- **Grafana** (<http://localhost:3000>) opens on the dashboard *Tamagotchi Go: services, broker and logs*: replicas, requests and load per service, gateway statuses and latency, queues, breakers, reroutes, topic events, deliveries and log panels. A second dashboard, *Tamagotchi Go: database cluster, cache, sagas and warehouse (Lab 5)*, shows the leader and replication lag, cache hit ratios, saga outcomes, ETL runs and SQL panels on the warehouse.
- **Prometheus** (<http://localhost:9090>) scrapes the broker, the gateway, Service Discovery (which exports every replica's health and load), the ETL service, the three Patroni nodes and itself, and keeps two days ([monitoring/prometheus.yml](monitoring/prometheus.yml)).
- **Logs:** Alloy sends every container's output to Loki ([monitoring/config.alloy](monitoring/config.alloy)).
- **Alerts:** Service Discovery sends high load and replicas going down to Discord or Telegram (`ALERT_*` in `.env`).

### Broker queues and dead letters

```sh
curl http://localhost:8090/v1/queues          # every service's queue and replicas (load, in flight, breaker)
curl http://localhost:8090/v1/topics          # topics, subscribers and counters
curl http://localhost:8090/v1/dead-letters    # the dead-letter channel (?topic=&subscriber=&limit=)
curl http://localhost:8089/v1/services        # replicas with grpc_port and topics
```

- A delivery goes to the dead-letter channel when the subscriber rejects it, when it fails 6 times (retries after 1, 2, 4, 8 and 16 s), or when the event is older than 1 hour.
- While a subscriber has no replica to take it, a delivery waits without using an attempt. A service keeps its subscriptions for 24 hours after its last replica left.
- `POST /v1/dead-letters/{id}/replay` sends one back with fresh attempts, and `DELETE /v1/dead-letters/{id}` drops it. Both need `Authorization: Bearer <BROKER_ADMIN_TOKEN>`.

### Database cluster and failover

```sh
curl -s localhost:8008/cluster                     # members, roles, lag
docker compose exec pg-1 /opt/patroni/bin/patronictl -c /etc/patroni/patroni.yml list
docker compose exec pg-1 /opt/patroni/bin/patronictl -c /etc/patroni/patroni.yml switchover --leader pg-1 --force
docker compose stop <leader>                       # failover: a replica takes over in about 2 s
```

The `switchover` line assumes `pg-1` is the leader (see `list`) and hands over to the synchronous standby; Patroni refuses any other candidate. Measured on the full stack ([Lab 5 conventions](docs/lab-5-conventions.md), section 3): a stopped leader is replaced in about 2 s, and a crashed one in about 22 s (the lock has to expire). No acknowledged write was lost, and the old leader rejoins as a replica.

## Communication contract

### Data management and common conventions

Each service is the only writer to its database. Cross-service IDs are references, not cross-database foreign keys. Reads go through the owner API; projections are explicitly non-authoritative. Amounts and XP use non-negative integer units. No floating-point money.

- Public paths start `/api/v1`; internal paths start `/internal/v1`. Each path belongs to the service under which it is listed. Internal routes are not public client APIs: the gateway answers `404` for them, and services reach them through the message broker.
- Requests and responses are JSON (`application/json`), except `204` responses and WebSocket upgrades. Names are `snake_case`.
- Type notation below: `Id` = UUID string; `Time` = RFC 3339 UTC string; `Int` = signed 32-bit JSON integer; `Long` = JSON integer from 0 through 9,007,199,254,740,991; `Number` = finite JSON number; `Bool` = boolean; `T[]` = array; `T?` = optional field; `T | null` = required nullable field. Other fields are required. Definitions are schemas, not literal JSON.
- `Map<Number>` means an object with string keys and numeric values. For care statistics, keys, limits and interpretation come from the pet's pinned package definition. Unknown stat keys are rejected; global normalization is not performed.
- Public auth uses `Authorization: Bearer <JWT>`, issued by User Management. Only the **gateway** checks it: signature, issuer, audience, expiry and subject, with User Management's JWKS. It does not forward the token; it sets `X-Auth-User-Id`, `X-Auth-Roles` and `X-Gateway-Secret`, and services trust those identity headers only next to that secret. Access tokens last 15 minutes; hashed opaque refresh tokens last seven days and rotate on refresh. Admin status is provisioned administratively, never accepted from registration input, and travels in the token's `roles` claim. Guild/package roles come from their authoritative service.
- Internal requests use one token per service (`*_SERVICE_TOKEN`). The broker checks it, removes client-supplied identity headers and sets `X-Service-Name` and `X-Gateway-Secret`. Each endpoint still enforces its listed role. Trusted package backends have no token in this stack, so nothing can currently call the two routes listed for them below.
- `Idempotency-Key: <UUID>` identifies a command that may be retried; once a replica has received a `POST` or `PATCH`, the broker sends it to another one only if it carries the key. User Management and Map require it on mutating routes (except login, refresh and logout), keep the success response for 24 hours and answer `409` when the key is reused with another body. Battle and Tamagotchi store answers under the key when it is sent. The rule for every service is that the same key and body return the original result. Guild, Notification, Monster Raid and Package Registry accept the key but do not do this yet (their Lab 1 notes), so a retried raid attack, schedule or definition is applied twice ([#95](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/95), [#96](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/96)). Business operation IDs for wallets, matches, raids and pet settlement remain with their ledger permanently.
- Lists accept `limit: Int?` (default 20, range 1–100) and `cursor: string?`, ordered by creation time then ID unless specified. `Page<T> = {items: T[], next_cursor: string | null}`. Cursors are opaque and scoped to the query and caller. Empty lists return `200` with `items: []`.
- Calls between services go through the message broker: one attempt gets 2 s, and the whole request, queue wait and reroutes included, 4.5 s. Unavailable dependencies yield `503`, not invented data or a successful reward. Persisted settlement workers may retry later with backoff and expose pending status.
- Shared errors: `400` malformed JSON, `401` unauthenticated, `403` forbidden, `404` missing resource, `409` state/version/idempotency conflict, `422` invalid field values, `429` throttled, `503` dependency unavailable. `429` and retryable `503` include `Retry-After` seconds. Endpoint tables describe success bodies; common errors apply as appropriate.
- Every service also serves `GET /health` and `GET /status` on its own port.

```text
Error = {code: string, message: string, request_id: Id,
         details: {field: string, reason: string}[]}
User = {user_id: Id, username: string, display_name: string}
Tokens = {access_token: string, refresh_token: string, token_type: "Bearer", expires_in: Int}
Operation = {operation_id: Id, status: "applied", applied_at: Time}
```

Example error (`409`):

```json
{"code":"PET_BUSY","message":"A selected pet is already reserved for another activity.","request_id":"451d407b-2468-4ab0-b164-09855ca01987","details":[]}
```

### User Management API

```text
Friendship = {friendship_id: Id, requester_id: Id, recipient_id: Id,
              status: "pending" | "accepted", created_at: Time}
Relationships = {user_id: Id, friend_ids: Id[], enemy_ids: Id[]}
Wallet = {user_id: Id, currency: "global" | "local", package_id: Id | null, balance: Long}
WalletEntry = {entry_id: Id, operation_id: Id, user_id: Id, currency: "global" | "local",
               package_id: Id | null, delta: Int, balance_after: Long, created_at: Time}
CurrencySettlement = {operation_id: Id, source_kind: "battle" | "raid", source_id: Id,
                      winner_id: Id | null, loser_id: Id | null, recipient_ids: Id[],
                      reward_per_recipient: Int, loser_penalty: Int,
                      rules_version: Int | null, definition_id: Id | null, definition_version: Int | null}
WalletResult = {operation: Operation, entries: WalletEntry[]}
```

| Method / path | Caller | Request / extra query | Success |
| --- | --- | --- | --- |
| `POST /api/v1/users` | Anonymous | `{username: string, email: string, password: string, display_name: string}` | `201 User`; unique username/email; hash password; never return it |
| `POST /api/v1/auth/login` | Anonymous | `{email: string, password: string}` | `200 Tokens` |
| `POST /api/v1/auth/refresh` | Refresh holder | `{refresh_token: string}` | `200 Tokens`; rotate token atomically |
| `POST /api/v1/auth/logout` | Refresh holder | `{refresh_token: string}` | `204`; revoke refresh session |
| `GET /api/v1/auth/jwks` | Public | None | `200 {keys: {kty: "RSA", kid: string, use: "sig", alg: "RS256", n: string, e: string}[]}`; public signing keys |
| `GET /api/v1/users/me` | User | None | `200 User` |
| `PATCH /api/v1/users/me` | User | `{display_name: string}` | `200 User` |
| `GET /api/v1/users/{user_id}` | User | None | `200 User`; public profile only |
| `POST /api/v1/friendships` | User | `{recipient_id: Id}` | `201 Friendship` pending; no self/duplicate requests; `404 USER_NOT_FOUND` for an unknown or erased recipient ([#92](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/92)) |
| `PUT /api/v1/friendships/{friendship_id}/acceptance` | Recipient | `{}` | `200 Friendship` accepted |
| `DELETE /api/v1/friendships/{friendship_id}` | Either party | None | `204`; decline, cancel or unfriend |
| `GET /api/v1/friendships` | User | Pagination | `200 Page<Friendship>` involving caller |
| `PUT /api/v1/enemies/{user_id}` | User | `{}` | `200 Relationships`; directional marker, no self marker; `404 USER_NOT_FOUND` for an unknown or erased user ([#92](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/92)) |
| `DELETE /api/v1/enemies/{user_id}` | User | None | `204` |
| `GET /api/v1/relationships` | User | None | `200 Relationships` for self |
| `GET /api/v1/wallets` | User | None | `200 {wallets: Wallet[]}` for self |
| `GET /api/v1/wallet-entries` | User | Pagination; `currency: "global" \| "local"?`, `package_id: Id?` | `200 Page<WalletEntry>` for self |
| `GET /internal/v1/users/{user_id}` | Guild, Registry, Battle, Map | None | `200 User` |
| `GET /internal/v1/users/{user_id}/relationships` | Map, Guild | None | `200 Relationships` |
| `POST /internal/v1/wallets/settlements` | Battle or Raid | `CurrencySettlement` | `200 WalletResult`; same operation is applied once |
| `POST /internal/v1/wallets/local-operations` | Trusted package backend | `{operation_id: Id, package_id: Id, user_id: Id, delta: Int, reason: string}` | `200 WalletResult`; caller bound to package and registered user; insufficient funds `409` |
| `DELETE /api/v1/users/me` | User | None | `202` Saga; starts the [account-deletion saga](#account-deletion-saga) |
| `POST /internal/v1/users/batch` | Guild, Registry, Battle, Map | `{user_ids: Id[]}`, 1–500 IDs | `200 {users: User[]}` in request order; unknown IDs omitted |

Friends and enemies are mutually exclusive for a given user's view: marking an accepted friend as enemy requires removing the friendship first (`409` otherwise). Accepting a friendship while either side marks the other as enemy also returns `409`. Enemy marking is not a block and does not prevent combat. A global wallet starts at zero. A local wallet is lazily created after verifying Registry registration. For battle settlement, `recipient_ids` contains only `winner_id`, `rules_version` is 1 and definition fields are null; validate the version-1 constants below. For raids, winner/loser and rules_version are null, penalty is zero, and definition fields reference the immutable Registry reward policy. Only Battle can submit battle operations and only Raid can submit raid operations. Recipient IDs must be unique and authenticated coordinator input; ordinary users cannot call settlement. Atomically credit all recipients and debit `min(loser_balance, loser_penalty)`; balances never become negative. Unique `(source_kind, source_id)` prevents a second settlement even with a different operation ID. An account that is being deleted or is deleted cannot log in or refresh (`401 ACCOUNT_DISABLED`).

### Tamagotchi API

```text
CombatType = "flame" | "nature" | "earth" | "electric" | "water" | "shadow"
Pet = {pet_id: Id, owner_id: Id, package_id: Id, name: string, type: CombatType,
       xp: Long, level: Int, sprite_urls: string[], definition_version: Int,
       care_stats: Map<Number>, version: Int, created_at: Time}
Selection = {user_id: Id, primary_pet_id: Id | null, secondary_pet_id: Id | null, version: Int}
ReservationRequest = {activity_id: Id, kind: "battle" | "raid",
                      participants: {user_id: Id, primary_pet_id: Id, secondary_pet_id: Id | null}[]}
Reservation = {reservation_id: Id, activity_id: Id, kind: "battle" | "raid",
               status: "reserved" | "committed" | "released", pets: Pet[]}
PetSettlement = {operation_id: Id, reservation_id: Id,
                 xp_awards: {pet_id: Id, amount: Int}[],
                 transfer: {pet_id: Id, from_user_id: Id, to_user_id: Id} | null}
PetSettlementResult = {operation: Operation, pets: Pet[], selections: Selection[]}
```

| Method / path | Caller | Request / extra query | Success |
| --- | --- | --- | --- |
| `POST /api/v1/tamagotchis` | Registered package user | `{package_id: Id, name: string, type: CombatType}` | `201 Pet`; one starter per `(user_id, package_id)`; initial stats/sprites from Registry |
| `GET /api/v1/tamagotchis` | User | Pagination; `owner_id: Id?` (defaults self) | `200 Page<Pet>`; another owner's view omits `care_stats` (see visibility below) |
| `GET /api/v1/tamagotchis/{pet_id}` | User | None | `200 Pet` for owner; otherwise `200 PetPublic` |
| `PATCH /api/v1/tamagotchis/{pet_id}` | Owner | `{name: string, expected_version: Int}` | `200 Pet`; no direct level/owner/type edits |
| `GET /api/v1/tamagotchi-selections/me` | User | None | `200 Selection` |
| `PUT /api/v1/tamagotchi-selections/me` | User | `{primary_pet_id: Id, secondary_pet_id: Id \| null, expected_version: Int}` | `200 Selection`; own distinct unlocked pets |
| `GET /api/v1/tamagotchi-types` | User | None | `200 {types: {type: CombatType, strong_against: CombatType, weak_against: CombatType}[]}` |
| `PUT /internal/v1/tamagotchis/{pet_id}/care-stats` | Pet's trusted package backend | `{care_stats: Map<Number>, expected_version: Int}` | `200 Pet`; complete validated replacement, version increment; busy pet `409` |
| `GET /internal/v1/tamagotchis/{pet_id}` | Battle, Raid | None | `200 Pet` |
| `POST /internal/v1/tamagotchi-reservations` | Battle, Raid | `ReservationRequest` | `201 Reservation`; validate and lock the whole requested set atomically |
| `GET /internal/v1/tamagotchi-reservations/{reservation_id}` | Creating service | None | `200 Reservation` |
| `POST /internal/v1/tamagotchi-reservations/{reservation_id}/release` | Creating service | `{}` | `200 Reservation`; release only an unsettled reservation |
| `POST /internal/v1/tamagotchi-settlements` | Reservation's creating service | `PetSettlement` | `200 PetSettlementResult`; awards/transfer/selection repair applied atomically |

`PetPublic` contains every `Pet` field **except** `care_stats`, `definition_version` and `version`. The list response is `Page<Pet>` for self and `Page<PetPublic>` for others; no mixed visibility. All pet names are 1–40 characters. New pets have XP 0 and level 1. Starter uniqueness still holds after losing/transferring that pet. A user without a primary can select another owned pet or create a starter from a different registered package; no replacement farming.

Selections reference existing pet IDs, never copies. A new first pet becomes primary. Secondary is optional for general care, but required for PvP; raids use only primary. Reservation verifies the submitted selection against the current stored selection, ownership, distinctness and lack of any other reservation. A PvP reservation covers both users and all four pets in one local transaction; raid reservations cover one participant at a time. Changing selection, care values or ownership for a reserved pet is blocked. Reservations are not silently expired: their owning coordinator explicitly settles/releases them and recovery reconciles unfinished activities.

Battle can request only battle-kind reservations, with exactly two distinct users/four distinct pets. Raid can request only raid-kind reservations, with one user/primary and secondary null. Enforce unique battle activity per creating service and unique raid `(activity_id, user_id)` reservation; identical business retries return the original reservation, conflicting participant sets return `409`. Lock rows in stable ID order. Release is idempotent: an already committed reservation is returned unchanged, never undone; settlement of a released reservation is a conflict. XP award pet IDs are unique and drawn from the reservation, with non-negative amounts. Battle awards cover all four pets; a rewarded raid covers its primary only. Trusted coordinators compute amounts; users cannot call these APIs. Increment optimistic versions on changed records.

Each reservation can be settled once; repeated identical operation returns the saved result, conflicting settlement returns `409`. XP applies to the snapshotted pet IDs before transfer. A battle transfer must be the loser's reserved primary to the winning participant; raid transfer must be null. The loser's remaining secondary becomes primary and their secondary reference clears. The winner keeps their existing selections and gains the captured pet as another owned pet. Commit releases all reservation locks atomically. XP is cumulative and level is `1 + floor(xp / 100)`.

### Battle API

```text
Loadout = {primary_pet_id: Id, secondary_pet_id: Id, boost: "none" | "guard" | "power"}
Fighter = {user_id: Id, loadout: Loadout, hp: Int, max_hp: Int,
           primary_level: Int, secondary_level: Int, primary_type: CombatType,
           care_bonus: Number, defense_active: Bool, power_pending: Bool, boost_used: Bool}
Battle = {battle_id: Id, challenger_id: Id, opponent_id: Id,
          state: "pending" | "preparing" | "active" | "settling" | "completed" | "declined" | "cancelled" | "expired",
          fighters: Fighter[], turn_user_id: Id | null, turn_number: Int, version: Int,
          winner_id: Id | null, rules_version: Int, created_at: Time, expires_at: Time,
          turn_deadline: Time | null, reservation_id: Id | null,
          settlement: {pets: "pending" | "applied", currency: "pending" | "applied"} | null}
BattleAction = {action_id: Id, battle_id: Id, actor_id: Id, turn_number: Int,
                action: "attack" | "defend" | "boost" | "surrender", damage: Int, created_at: Time}
ActionResult = {action: BattleAction, battle: Battle}
BattleRules = {version: Int, winner_currency: Int, loser_penalty: Int,
               winner_xp: Int, loser_xp: Int, primary_xp_percent: Int,
               turn_seconds: Int, challenge_seconds: Int, max_turns: Int}
```

| Method / path | Caller | Request / extra query | Success |
| --- | --- | --- | --- |
| `GET /api/v1/battle-rules` | User | None | `200 BattleRules`; version 1 is defined below |
| `POST /api/v1/battles` | User | `{opponent_id: Id, loadout: Loadout}` | `201 Battle` pending; no self challenge; opponent exists |
| `GET /api/v1/battles` | User | Pagination; `state: string?` (Battle state enum) | `200 Page<Battle>` involving caller |
| `GET /api/v1/battles/{battle_id}` | Participant | None | `200 Battle` |
| `POST /api/v1/battles/{battle_id}/accept` | Opponent | `{loadout: Loadout}` | `202 Battle` preparing; client polls until active/cancelled |
| `POST /api/v1/battles/{battle_id}/decline` | Opponent | `{}` | `200 Battle` declined; pending only |
| `POST /api/v1/battles/{battle_id}/cancel` | Challenger | `{}` | `200 Battle` cancelled; pending only |
| `POST /api/v1/battles/{battle_id}/actions` | Participant | `{action: "attack" \| "defend" \| "boost" \| "surrender", expected_version: Int}` | `201 ActionResult`; turn/version checked atomically |
| `GET /api/v1/battles/{battle_id}/actions` | Participant | Pagination | `200 Page<BattleAction>` ordered by turn then action ID |

The Battle Service also owns lightweight challenge creation/matching because the topic defines no separate matchmaking service. One preparing/active/settling battle per user; multiple pending invitations do not reserve pets. Pending `fighters` is empty: loadouts remain private until both players accept and snapshots are created. Accept atomically moves to preparing; a persisted worker obtains the reservation, retrieves the exact Registry definition versions and creates fighters. Preparation validation failure cancels the battle and releases any reservation; temporary dependency failure remains preparing for retry. Pending challenges expire after 120 seconds. Both users must have a primary and secondary; selection is rechecked at reservation time.

### Guild API and chat

```text
Guild = {guild_id: Id, name: string, leader_id: Id, created_at: Time}
Member = {guild_id: Id, user_id: Id, role: "leader" | "officer" | "member", joined_at: Time}
GuildInvite = {invite_id: Id, guild_id: Id, inviter_id: Id, invitee_id: Id,
               state: "pending" | "accepted" | "declined" | "cancelled", created_at: Time}
Message = {message_id: Id, client_message_id: Id, guild_id: Id,
           author_id: Id, text: string, sent_at: Time}
```

| Method / path | Caller | Request / extra query | Success |
| --- | --- | --- | --- |
| `POST /api/v1/guilds` | User without guild | `{name: string}` | `201 Guild`; caller becomes leader |
| `GET /api/v1/guilds` | User | Pagination | `200 Page<Guild>`; guild directory |
| `GET /api/v1/guilds/{guild_id}` | User | None | `200 Guild` |
| `PATCH /api/v1/guilds/{guild_id}` | Leader | `{name: string}` | `200 Guild` |
| `GET /api/v1/guilds/{guild_id}/members` | Member | Pagination | `200 Page<Member>` |
| `POST /api/v1/guilds/{guild_id}/invites` | Leader/officer | `{invitee_id: Id}` | `201 GuildInvite`; accepted friend of inviter, at least one shared package |
| `GET /api/v1/guild-invites` | User | Pagination | `200 Page<GuildInvite>` addressed to caller |
| `POST /api/v1/guild-invites/{invite_id}/accept` | Invitee | `{}` | `200 Member`; pending invite and no existing guild; recheck eligibility |
| `POST /api/v1/guild-invites/{invite_id}/decline` | Invitee | `{}` | `200 GuildInvite` declined |
| `DELETE /api/v1/guild-invites/{invite_id}` | Leader or inviter | None | `204`; cancel pending invite |
| `PATCH /api/v1/guilds/{guild_id}/members/{user_id}` | Leader | `{role: "officer" \| "member"}` | `200 Member`; cannot demote self |
| `POST /api/v1/guilds/{guild_id}/leadership` | Leader | `{new_leader_id: Id}` | `200 Guild`; atomically transfer to existing member, former leader becomes officer |
| `DELETE /api/v1/guilds/{guild_id}/members/{user_id}` | Self, or leader removing another member | None | `204`; leader must transfer or disband first |
| `DELETE /api/v1/guilds/{guild_id}` | Leader | None | `204`; disband and close chat; historical raid snapshots survive |
| `GET /api/v1/guilds/{guild_id}/messages` | Member | Pagination; `after_message_id: Id?` for reconnect | `200 Page<Message>` chronological; cursor and after-ID mutually exclusive |
| `POST /api/v1/guilds/{guild_id}/messages` | Member | `{client_message_id: Id, text: string}` | `201 Message`; the same rules as `chat.send` |
| `POST /api/v1/guilds/{guild_id}/chat-tickets` | Member | `{}` | `201 {ticket: string, expires_at: Time}`; single-use, 30 seconds |
| `GET /api/v1/guilds/{guild_id}/ws` | Ticket holder | Query `ticket: string` | Through the gateway `200 {ws_url}`; the client then connects to that URL on Guild: `101` WebSocket upgrade |
| `GET /internal/v1/guilds/{guild_id}/members/{user_id}` | Raid | None | `200 Member`; absent membership `404` |
| `GET /internal/v1/guilds/{guild_id}` | Registry, Raid | None | `200 Guild`; verify target guild exists |

One guild per user; unique case-insensitive guild name, 3–50 characters, at most 100 members (acceptance beyond capacity returns `409`). A guild has exactly one leader. Channel is the guild itself for Lab 0's initial design. Socket messages use JSON:

| Direction / type | Fields | Result |
| --- | --- | --- |
| Client `chat.send` | `{type: "chat.send", client_message_id: Id, text: string}` | Text 1–2000 characters; guild and author derived from verified connection |
| Server `chat.ack` | `{type: "chat.ack", client_message_id: Id, message_id: Id}` | Sent only after persistence |
| Server `chat.message` | `{type: "chat.message", message: Message}` | Broadcast to current guild members |
| Server `chat.error` | `{type: "chat.error", client_message_id: Id \| null, error: Error}` | No message broadcast on failure |

Unique `(author_id, client_message_id)` prevents duplicate sends; different text with reused ID is a conflict. Recheck membership on every send and before delivery; removal/disband closes access immediately. Heartbeat every 30 seconds; two missed pong responses close the socket. Auth expiry closes with `1008`, normal closure uses `1000`. Reconnect with a new ticket and REST `after_message_id`; deleted/nonexistent anchor returns `404`, never silently skips history. Redact ticket query strings from logs. Guild runs as two replicas: tickets are in the database, and chat events reach every replica through Postgres `LISTEN`/`NOTIFY`, so every connected member receives persisted messages.

### Notification API

```text
Device = {device_id: Id, platform: "web" | "android" | "ios", created_at: Time}
Preferences = {push_enabled: Bool, disabled_types: string[]}
Notification = {notification_id: Id, type: string, title: string, body: string,
                resource_type: string, resource_id: Id, read_at: Time | null, created_at: Time}
```

| Method / path | Caller | Request / extra query | Success |
| --- | --- | --- | --- |
| `POST /api/v1/notification-devices` | User | `{firebase_token: string, platform: "web" \| "android" \| "ios"}` | `201 Device`; unique active token, bind/rebind to authenticated user |
| `DELETE /api/v1/notification-devices/{device_id}` | Device owner | None | `204` |
| `GET /api/v1/notification-preferences` | User | None | `200 Preferences` |
| `PUT /api/v1/notification-preferences` | User | `Preferences` | `200 Preferences`; disabled types must be listed notification event names |
| `GET /api/v1/notifications` | User | Pagination; `unread: Bool?` | `200 Page<Notification>` for self |
| `PUT /api/v1/notifications/{notification_id}/read` | Recipient | `{}` | `200 Notification` |

No public endpoint allows sending notifications to arbitrary users. Event handling creates one inbox entry per `(event_id, recipient_id)` and separate per-device delivery jobs. Preferences suppress push, not inbox persistence. Invalid Firebase tokens are removed; transient sends retry with bounded backoff, then become failed delivery jobs. FCM payload is `{data: {notification_id: string, type: string, resource_type: string, resource_id: string}}`; clients fetch authorized content from the inbox. Duplicate push delivery is possible, so clients deduplicate by notification ID. Raw coordinates, care stats and credentials are excluded from push payloads.

### Map API

```text
Location = {latitude: Number, longitude: Number, accuracy_m: Number, recorded_at: Time}
LocatedUser = {user: User, latitude: Number, longitude: Number, accuracy_m: Number,
               recorded_at: Time, distance_m: Number | null, relationship: "friend" | "enemy" | "unknown"}
```

| Method / path | Caller | Request / extra query | Success |
| --- | --- | --- | --- |
| `PUT /api/v1/map/location` | User | `Location` | `200 {accepted: Bool, location: Location}`; stale update returns false and retained location |
| `GET /api/v1/map/users` | User | None | `200 {users: LocatedUser[], generated_at: Time}`; latest visible users |
| `DELETE /api/v1/map/location` | User | None | `204`; stop sharing and clear current proximity memberships |
| `GET /api/v1/map/stream` | User | None | `200 text/event-stream`: `users` (the body of `GET /api/v1/map/users`) whenever it changes, `error`, `ping` every 15 s |

Latitude is −90..90, longitude −180..180, accuracy is positive. Accept only strictly newer updates, at most 30 seconds in the future and 120 seconds old. Invalid time/coordinates return `422`. Locations become stale after 120 seconds and are omitted, including friends/enemies. "Always visible" means no distance cutoff for friends/enemies with a fresh shared location, not fabricated or indefinitely retained coordinates. Friends/enemies can still be returned if the caller has no fresh location; their `distance_m` is then null. Unknown users require fresh locations for both parties and distance ≤6 m. Return at most 500 users, prioritizing relationships then nearest strangers; an implementation needing more must version this contract with map tiling/pagination.

While an account is being deleted, and afterwards, that user is on nobody's map, and their `PUT /api/v1/map/location` answers `409 ACCOUNT_BEING_DELETED`.

For fresh unrelated users, emit one `UsersNearby` per proximity entry, addressed to both. Use canonical sorted pair IDs and an atomic pair-state update to prevent simultaneous updates generating duplicates. Re-arm only after distance >10 m or a location becomes stale/deleted, with a 60-second notification cooldown. Map never creates a friendship or battle itself.

### Monster Raid API

```text
Raid = {raid_id: Id, schedule_id: Id, definition_id: Id, definition_version: Int, guild_id: Id,
        state: "active" | "settling" | "completed" | "failed" | "cancelled",
        hp: Long, max_hp: Long, starts_at: Time, ends_at: Time, participant_limit: Int,
        version: Int, settlement_pending: Int}
RaidParticipant = {raid_id: Id, user_id: Id, pet_id: Id, reservation_id: Id,
                   damage: Long, joined_at: Time, reward_status: "pending" | "applied" | "ineligible"}
RaidAttack = {attack_id: Id, raid_id: Id, user_id: Id, damage: Int, remaining_hp: Long, created_at: Time}
```

| Method / path | Caller | Request / extra query | Success |
| --- | --- | --- | --- |
| `GET /api/v1/raids` | User | Pagination; `guild_id: Id` | `200 Page<Raid>`; must be current guild member |
| `GET /api/v1/raids/{raid_id}` | Current guild member or recorded participant | None | `200 Raid` |
| `GET /api/v1/raids/{raid_id}/events` | Current guild member or recorded participant | None | `200 text/event-stream`: `raid` snapshot and state changes, `attack` with `remaining_hp`, `ping` every 15 s; ends when the raid is terminal (added in Lab 2, see [Sabina's Lab 2 notes](docs/lab-2-contract-sabina.md)) |
| `POST /api/v1/raids/{raid_id}/participants` | Current guild member | `{primary_pet_id: Id}` | `201 RaidParticipant`; reserve selected primary and verify capacity |
| `GET /api/v1/raids/{raid_id}/participants` | Current guild member or participant | Pagination | `200 Page<RaidParticipant>` |
| `POST /api/v1/raids/{raid_id}/attacks` | Participant who remains a guild member | `{}` | `201 RaidAttack`; max one accepted attack per second per user, otherwise `429` |
| `GET /internal/v1/raids/by-schedule/{schedule_id}` | Registry | None | `200 Raid`; not yet consumed `404` |

An activation event creates exactly one raid per schedule ID; the target guild must exist. The scheduled start time and duration determine the deadline, not delivery time. An activation received after its deadline creates a failed raid. A cancellation arriving first leaves a schedule tombstone so later activation cannot resurrect it. Join uses a persisted join attempt and idempotent pet reservation; if capacity/lifecycle checks fail after reservation, release it. Attacks use a per-raid lock/atomic HP update, server timestamp and unique request ID; HP cannot drop below zero. The transaction that kills the monster also chooses settlement, preventing timer/cancel races from settling twice.

Guild membership is checked on joining and attacking. Leaving/kicking prevents further attacks, but historical contributions and earned rewards remain. Disbanded guild membership checks prevent further joins/attacks; the timer eventually fails the raid if it cannot complete. No duplicate participation; a pet cannot simultaneously raid or battle.

### Package Registry API

```text
StatRule = {key: string, min: Number, max: Number, initial: Number,
            bonus_when: "gte" | "lte", threshold: Number, combat_bonus: Number}
CareDefinition = {package_id: Id, version: Int, stats: StatRule[], sprite_urls: string[], created_at: Time}
Package = {package_id: Id, name: string, app_version: string, description: string,
           status: "active" | "inactive", developer_id: Id, current_definition_version: Int}
PackageMember = {package_id: Id, user_id: Id, role: "developer" | "moderator"}
Registration = {package_id: Id, user_id: Id, registered_at: Time}
Monster = {name: string, description: string, sprite_urls: string[], max_hp: Long,
           attack: Int, defense: Int, weak_to: CombatType[], resistant_to: CombatType[],
           special: "none" | "armored"}
RaidDefinition = {definition_id: Id, version: Int, monster: Monster, duration_seconds: Int,
                  participant_limit: Int, currency_reward: Int, xp_reward: Int, created_at: Time}
RaidSchedule = {schedule_id: Id, definition_id: Id, definition_version: Int, guild_id: Id,
                starts_at: Time, state: "scheduled" | "activated" | "cancelled", revision: Int}
```

| Method / path | Caller | Request / extra query | Success |
| --- | --- | --- | --- |
| `POST /api/v1/packages` | Global admin | `{name: string, app_version: string, description: string, developer_id: Id, stats: StatRule[], sprite_urls: string[]}` | `201 Package`; definition version 1; developer must exist |
| `GET /api/v1/packages` | User | Pagination | `200 Page<Package>`; active only for ordinary users |
| `GET /api/v1/packages/{package_id}` | User | None | `200 Package`; inactive accessible to registered users/staff/admin |
| `PATCH /api/v1/packages/{package_id}` | Developer or admin | `{app_version: string?, description: string?, status: "active" \| "inactive"?}` | `200 Package`; at least one field |
| `GET /api/v1/packages/{package_id}/staff` | Package staff/admin | None | `200 {members: PackageMember[]}` |
| `PUT /api/v1/packages/{package_id}/moderators/{user_id}` | Developer/admin | `{}` | `200 PackageMember`; role moderator |
| `DELETE /api/v1/packages/{package_id}/moderators/{user_id}` | Developer/admin | None | `204`; cannot remove developer |
| `POST /api/v1/packages/{package_id}/care-definitions` | Package staff/admin | `{stats: StatRule[], sprite_urls: string[]}` | `201 CareDefinition`; next immutable version |
| `GET /api/v1/packages/{package_id}/care-definitions/{version}` | Registered user, staff/admin | None | `200 CareDefinition` |
| `POST /api/v1/packages/{package_id}/registrations` | User | `{}` | `201 Registration`; active package only, unique membership |
| `GET /api/v1/package-registrations/me` | User | None | `200 {registrations: Registration[]}` |
| `GET /internal/v1/users/{user_id}/package-registrations` | Guild, User Management, Tamagotchi | None | `200 {registrations: Registration[]}` |
| `GET /internal/v1/packages/{package_id}/care-definitions/{version}` | Tamagotchi, Battle, Raid | None | `200 CareDefinition`; immutable versions available even if inactive |
| `GET /internal/v1/packages/{package_id}` | Tamagotchi | None | `200 Package` |
| `POST /api/v1/raid-definitions` | Global admin | `{monster: Monster, duration_seconds: Int, participant_limit: Int, currency_reward: Int, xp_reward: Int}` | `201 RaidDefinition` version 1 |
| `POST /api/v1/raid-definitions/{definition_id}/versions` | Global admin | Same body as creation | `201 RaidDefinition`; new immutable version |
| `GET /api/v1/raid-definitions` | Global admin | Pagination | `200 Page<RaidDefinition>` latest versions |
| `GET /api/v1/raid-definitions/{definition_id}/versions/{version}` | Global admin | None | `200 RaidDefinition` |
| `POST /api/v1/raid-schedules` | Global admin | `{definition_id: Id, definition_version: Int, guild_id: Id, starts_at: Time}` | `201 RaidSchedule` scheduled |
| `GET /api/v1/raid-schedules` | Global admin | Pagination | `200 Page<RaidSchedule>` |
| `POST /api/v1/raid-schedules/{schedule_id}/activate` | Global admin | `{}` | `202 RaidSchedule` activated; set start to now and enqueue request atomically |
| `POST /api/v1/raid-schedules/{schedule_id}/cancel` | Global admin | `{}` | `202 RaidSchedule` cancelled; emit cancellation; terminal raid outcomes are retained |
| `GET /internal/v1/raid-definitions/{definition_id}/versions/{version}` | Raid, User Management | None | `200 RaidDefinition` |

Definitions are immutable. Pets pin their creation version; updating a package affects new pets only until an explicit migration is designed. Require unique stat keys (1–32 stats), `min <= initial <= max`, threshold in range and bonus 0..0.10. Care bonuses sum and cap at 0.20. Sprite URLs must be HTTPS. No arbitrary scripts or formulas are executed from package configuration. Package staff assignment is distinct from global admin permission.

Monster HP must be positive; damage/defense/rewards non-negative; weaknesses and resistances must be disjoint. Duration is 60–86400 seconds and participant limit 1–100. Schedules reference an exact definition version. A persisted scheduler activates due schedules using a compare-and-set transition and an outbox, just like manual activation. Cancellation is the initial design's deactivation mechanism: stop a scheduled/active raid; reactivation requires a new schedule ID. Admin cancellation after the raid's terminal transaction does not undo rewards. Registry reports command state; Raid reports execution state.

### Asynchronous event contract

Events are broker topics. A publisher sends the JSON envelope below with gRPC `Broker.Publish` or `POST {broker}/v1/topics/{topic}/events`, authenticated by its service token. The broker stores the event and one delivery per subscribed service in SQLite before it answers `202`, then delivers to one replica of each subscriber: gRPC `ServiceEndpoint.Deliver`, or `POST /internal/v1/events`. A service subscribes by listing topics in its Service Discovery registration. Delivery is at least once. Publishers write events to a transactional outbox together with the business state and retry with the same event ID. Consumers deduplicate by event ID or make the effect idempotent.

```text
Event<T> = {event_id: Id, type: string, version: Int, producer: string,
            occurred_at: Time, correlation_id: Id, payload: T}
FriendRequested = {friendship_id: Id, requester_id: Id, recipient_id: Id}
UsersNearby = {encounter_id: Id, user_ids: Id[]}
GuildInvited = {invite_id: Id, guild_id: Id, inviter_id: Id, invitee_id: Id}
BattleRequested = {battle_id: Id, challenger_id: Id, opponent_id: Id}
BattleCompleted = {battle_id: Id, winner_id: Id, loser_id: Id, captured_pet_id: Id}
PetActivityStarted = {activity_id: Id, kind: "battle" | "raid", owner_ids: Id[], pet_ids: Id[]}
PetTransferred = {operation_id: Id, pet_id: Id, previous_owner_id: Id, new_owner_id: Id}
RaidActivationRequested = {schedule_id: Id, revision: Int, definition_id: Id,
                          definition_version: Int, guild_id: Id, starts_at: Time}
RaidCancellationRequested = {schedule_id: Id, revision: Int}
RaidStarted = {raid_id: Id, guild_id: Id, ends_at: Time}
RaidFinished = {raid_id: Id, guild_id: Id, state: "completed" | "failed" | "cancelled", participant_ids: Id[]}
```

User Management's other topics carry `user.registered` `{user_id, username, display_name}`, `friend.accepted` and `friend.removed` `{friendship_id, user_ids}`, and `enemy.marked` and `enemy.unmarked` `{user_id, enemy_id}`.

| Type / topic | Publisher | Subscriber | Notification recipient / effect |
| --- | --- | --- | --- |
| `FriendRequested` / `friend.requested` | User Management | Notification | Recipient |
| `UsersNearby` / `users.nearby` | Map | Notification | Exactly the two distinct sorted user IDs |
| `GuildInvited` / `guild.invited` | Guild | Notification | Invitee |
| `BattleRequested` / `battle.requested` | Battle | none | — |
| `BattleCompleted` / `battle.finished` | Battle | Tamagotchi | Records the result; published after settlement |
| `PetActivityStarted` / `pet.activity-started` | Tamagotchi | none | — |
| `PetTransferred` / `pet.transferred` | Tamagotchi | none | — |
| `RaidActivationRequested` / `raid.activation-requested` | Package Registry | Monster Raid | Create a raid once per schedule |
| `RaidCancellationRequested` / `raid.cancellation-requested` | Package Registry | Monster Raid | Record tombstone or cancel active raid and release pets |
| `RaidStarted` / `raid.started` | Monster Raid | Notification | Guild member snapshot resolved through Guild (internal API below) |
| `RaidFinished` / `raid.finished` | Monster Raid | Notification | Recorded participants |
| `user.registered`, `friend.accepted`, `enemy.marked` | User Management | none | — |
| `friend.removed`, `enemy.unmarked` | User Management | Map | Re-arms the proximity pair |

Additional internal endpoint owned by Guild: `GET /internal/v1/guilds/{guild_id}/members`, authorized to Notification, returns `200 {members: Member[]}`. Guilds are capped at 100 members, making this a bounded response. Resolve `RaidStarted` recipients once when processing the event and persist that recipient set; if the guild no longer exists, record the event as handled with no recipients. Dependency outages retry rather than treating membership as empty.

`version` is 1. `correlation_id` is the principal resource ID (battle, raid, schedule, friendship, encounter, invite or pet activity/operation). Producer and type must match the table; consumers reject invalid schemas/IDs. New optional fields are backward-compatible; changed semantics/removed fields require a new major event version. A rejected delivery goes to the dead-letter channel; a failed one is retried and then dead-lettered (see [Broker queues and dead letters](#broker-queues-and-dead-letters)). Business IDs also deduplicate where a duplicate event could be generated with a new event ID. Delivery order is not assumed; schedule revisions/tombstones handle cancellation before activation.

Example:

Wire `producer` identifiers are `user-management`, `map`, `guild`, `battle`, `tamagotchi`, `monster-raid` and `package-registry`, corresponding to the service names in the table.

```json
{
  "event_id": "cc4e4480-c668-4e34-a33e-8b28d879c99b",
  "type": "BattleRequested",
  "version": 1,
  "producer": "battle",
  "occurred_at": "2026-09-10T15:00:00Z",
  "correlation_id": "d50656a4-6dcf-4a8e-97fa-c0f42e2143ca",
  "payload": {
    "battle_id": "d50656a4-6dcf-4a8e-97fa-c0f42e2143ca",
    "challenger_id": "e0aa61e2-1c9b-4ec2-9bb2-f1284b2d29a0",
    "opponent_id": "9e8ea0a3-d10e-45ec-ade4-c2a66032f541"
  }
}
```

Notification still accepts `POST /internal/v1/dev/events` with the same envelope (its Postman collection uses it). Monster Raid's `POST /internal/v1/dev/raid-events` answers `404` in this stack.

### Designed, not implemented yet

The contract above includes parts that the lab notes record as missing, with no later note saying they were added:

- Package staff and moderator endpoints; the package developer is the only package staff ([Package Registry notes](docs/lab-1-contract-sabina.md)).
- The raid attack limit of one per second (`429`) ([Monster Raid notes](docs/lab-1-contract-sabina.md)).
- The persisted raid scheduler: a schedule is activated with `POST …/activate` ([Package Registry notes](docs/lab-1-contract-sabina.md)).
- Real Firebase delivery, with delivery jobs, retries and invalid-token cleanup ([Notification notes](docs/lab-3-contract-vica.md)).

## Game rules and cross-service operations

### PvP rules — initial version 1

- Six-type cycle: **flame → nature → earth → electric → water → shadow → flame**. An arrow means 1.5× damage; the reverse matchup gives 0.75×; identical or other pairs give 1×. Only the primary's type determines the matchup.
- Each fighter selects two distinct owned pets and one free, match-local boost (`none`, `guard` or `power`). Boosts are not persistent inventory in this baseline.
- Starting HP: `100 + 10 × primary_level + 5 × secondary_level`.
- Care bonus: for each selected pet, sum the bonuses of satisfied package-specific thresholds and cap at 0.20; the fighter's bonus is the mean of those two bonuses. Each pet uses its own pinned definition; missing/invalid definitions prevent battle preparation.
- Attack damage: `max(1, floor((10 + 2 × primary_level + secondary_level) × type_multiplier × (1 + care_bonus) × power_multiplier × defense_multiplier))`. Power multiplier is 1.5 for the next attack after a power boost, otherwise 1. Defense multiplier is 0.5 for the next received attack after defend/guard, otherwise 1. Effects do not stack and are consumed on that attack.
- `defend` sets defense active and consumes the turn. `boost` applies the selected power/guard once per match and consumes the turn; `none` or a used boost returns `409`. `attack` consumes the turn. `surrender` may be submitted by either participant at any time while active and immediately loses.
- Challenger moves first. One action per turn, enforced with `expected_version` and a row lock. Each turn lasts 30 seconds; timeout forfeits. At 100 accepted turns, the fighter with greater remaining HP proportion wins; an exact tie goes to the opponent (second mover). Server timers and actions use the same state lock.
- Winner gets **50 global currency, 100 pet XP and the loser's primary pet**. Loser loses up to **20 global currency** and receives **40 pet XP**. Split each player's XP 60% to primary (floor) and remainder to secondary using the pre-transfer pet IDs.

### Battle settlement and recovery

1. Persist the terminal outcome and intended rewards; transition active → settling. No more turns are accepted.
2. Call Tamagotchi settlement using a stable operation ID derived/persisted for the battle. Apply both players' pet XP, transfer the loser's primary, repair selections and release all pet locks in one local transaction.
3. Call User Management settlement with the battle ID and a stable operation ID. Credits/debit happen atomically in its database.
4. Persist each acknowledgement, then transition to completed and emit `BattleCompleted` from the outbox. Retries after lost responses reuse the operation IDs and bodies.

This is a **roll-forward saga**, not a distributed transaction. After pet settlement succeeds, transient wallet failure leaves the battle visibly settling; do not reverse a transfer that may already have subsequent history. The coordinator resumes after restart. Unique reservation/source IDs prevent duplicate XP, transfers or currency even when a caller retries with a new transport key. Preparing failures release reservations; a settling activity is never cancelled to bypass unfinished rewards.

### Raid rules and settlement

Raid attack damage is `max(1, floor((10 + 2 × primary_level) × type_multiplier × (1 + care_bonus)) - defense)`, with 1.5× for configured weakness, 0.75× for resistance and 1× otherwise. `armored` doubles defense. The primary's pinned care bonus is capped at 0.20. Monster `attack` is stored combat metadata reserved for later counterattack mechanics; version 1 is a clicker with no pet HP loss or equipped boosts. XP levels and damage are server-computed from the reserved snapshot.

On victory, every participant with at least one accepted damaging attack receives the definition's currency and XP reward. Total applied damage is capped at remaining HP. XP goes entirely to the reserved primary. A timer expiry or admin cancellation gives no rewards. Always release reservations for ineligible participants and unsuccessful raids. For successful raids, persist per-participant pet settlement operations and one batch wallet operation keyed by raid ID; retry until all apply, then complete and emit `RaidFinished`. Failure/cancellation similarly emits the terminal event after reservation cleanup. The terminal decision is immutable even when cancellation and the final attack race.

### Review scenarios for implementation

- Retry a battle action after a lost response; exactly one turn/damage application.
- Accept two battles or join a raid with the same pet concurrently; one reservation succeeds.
- Deliver reward commands/events twice; no duplicate currency, XP or captured pet.
- Crash between pet transfer and wallet credit; battle resumes in settling and completes once.
- Use two packages with different care keys and reversed healthy directions; bonuses follow each pinned definition.
- Reject forged owner/user IDs and care/XP updates from untrusted clients.
- Race final raid attack, deadline and cancellation; only one terminal outcome and one reward batch.
- Deliver schedule cancellation before activation; raid never starts afterwards.
- Send stale positions or simultaneous proximity updates; no incorrect location rollback or duplicate encounter event.
- Remove a guild member during chat; future reads/sends/delivery denied, reconnect recovers only authorized history.

<a id="lab-5--sharding-and-replication"></a>

## Data layer: replication, cache, warehouse and sagas

Lab 5 adds the data layer. The team contract is [docs/lab-5-conventions.md](docs/lab-5-conventions.md). The endpoints, data formats and verification of Mădălina's parts are in [docs/lab-5-contract-madalina.md](docs/lab-5-contract-madalina.md), Sabina's in [docs/lab-5-contract-sabina.md](docs/lab-5-contract-sabina.md), Vica's in [docs/lab-5-contract-vica.md](docs/lab-5-contract-vica.md), Sava's in [docs/lab-5-contract-sava.md](docs/lab-5-contract-sava.md), and the walk-through for the demo is [docs/lab-5-demo.md](docs/lab-5-demo.md).

### Database cluster and replication

- **Databases:** `pg-1`, `pg-2` and `pg-3` form a Patroni cluster: one leader and two streaming replicas, one of them synchronous, with the leader lock in etcd. A replica is promoted when the leader fails, and the old leader rejoins with `pg_rewind`.
- **Router:** services connect to `postgres:5432` (HAProxy), which always forwards to the current leader; port 5433 reaches the replicas, read-only.
- **During a database failover** User Management, Map, Monster Raid, Package Registry, Guild, Notification, Battle and Tamagotchi answer `503 DEPENDENCY_UNAVAILABLE` with `Retry-After: 2` while their database is unreachable (conventions section 3.3), which the broker does not count against the replica.

Commands and measured failover times are in [Database cluster and failover](#database-cluster-and-failover).

### Cache

The gateway and the broker share three Redis nodes (64 MB each, least-recently-used eviction, no persistence) and place every key with consistent hashing: MD5 positions on a 64-bit ring, 160 virtual nodes per node ([research and comparison with Redis Cluster](docs/lab-5-consistent-hashing.md)). A node that fails is skipped for 10 s. The cache never fails a request: an error or a 250 ms timeout is a miss.

- **Gateway:** caches successful GETs of packages, care and raid definitions, battle rules, pet types and user profiles (60 or 300 s), verified tokens and the JWKS. A successful write through the gateway makes that service's cached answers stale at once ([allowlist](docs/lab-5-conventions.md#42-what-the-gateway-caches)). A change that does not go through the gateway can stay stale for up to the TTL.
- **Broker:** caches User Management's `GET /internal/v1/users/{id}` for 60 s.

### Data warehouse and ETL

Every 60 s the ETL service reads every service database from a replica, as the read-only `etl_reader` (from the leader only when no replica answers), and loads a star schema `dw` in the `warehouse` database in one transaction ([tables read and schema](docs/lab-5-conventions.md#5-the-data-warehouse-and-the-etl-service-grades-3-and-4)). No email address, password, message text, device token or coordinate is copied. Grafana reads the warehouse as `dw_reader`.

### Account-deletion saga

`DELETE /api/v1/users/me` changes two databases, so it runs as a saga coordinated by the message broker instead of a two-phase commit. Steps: `deactivate-account` (User Management), `hide-from-map` (Map), `erase-account` (User Management, the pivot), `purge-map-data` (Map) and `leave-guilds` (Guild). A step refused before the pivot is compensated in reverse order, and so is a step the broker gave up on although its call may have reached the participant (*in doubt*, [#101](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/101)); after the pivot, the remaining steps are retried until they succeed ([protocol](docs/lab-5-conventions.md#6-distributed-transactions-the-account-deletion-saga-grades-8-and-9)). The sequence diagram is below the data formats.

### Endpoints of the data layer

The data formats follow the table.

| Service | Method and path | Who | What |
| --- | --- | --- | --- |
| Gateway | `DELETE /api/v1/users/me` | user | Starts the account-deletion saga: `202` Saga, `Location: /api/v1/sagas/{id}` |
| Gateway | `GET /api/v1/sagas/{id}` | the subject or an admin | Saga: status, current step, every step's status, attempts, replica, error |
| Gateway | `GET /api/v1/admin/sagas?type=&status=&limit=` | admin | `{"sagas": [Saga], "types"}` |
| Gateway | `GET /api/v1/admin/cache` | admin | Every cache node (up, keys, ring share, hits, misses) and the caching rules |
| Gateway | `GET /api/v1/admin/cache/locate?key=` | admin | `{"key", "ring_position", "node", "ttl_seconds"}` |
| Gateway | `GET /api/v1/admin/cache/simulation?keys=&add=&remove=&vnodes=` | admin | Keys moved and balance: the ring vs `hash % N` vs Redis Cluster slots |
| Gateway | `DELETE /api/v1/admin/cache` | admin | `{"flushed": {"cache-1": true, …}}` |
| Broker | `POST /v1/sagas`, `GET /v1/sagas`, `GET /v1/sagas/{id}` | the gateway, the operator | Start, list and read sagas |
| User Management | `POST /internal/v1/sagas/account-deletion/{user_id}/deactivate`, `/reactivate`, `/erase` | the broker only | Saga steps: `{"user_id", "saga_id", "step", "status", "changed", "removed"}` |
| Map | `POST /internal/v1/sagas/account-deletion/{user_id}/hide`, `/unhide`, `/purge` | the broker only | Saga steps: `{"user_id", "saga_id", "step", "hidden", "changed", "removed"}` |
| Guild | `POST /internal/v1/sagas/account-deletion/{user_id}/leave-guilds` | the broker only | Saga step: `{"user_id", "saga_id", "step", "changed", "guild_id", "was_leader", "new_leader_id", "disbanded", "cancelled_invites"}` |
| ETL | `GET /status`, `/metrics`, `/v1/runs`, `/v1/runs/{id}`, `/v1/warehouse` | anyone | The schedule, the runs (rows read and loaded, errors), the warehouse's tables |
| ETL | `POST /v1/runs`, `GET /v1/reports`, `GET /v1/reports/{name}` | `Bearer ETL_ADMIN_TOKEN` | Run now; analytics: `daily-activity`, `players`, `packages`, `raids`, `notifications`, `guilds`, `map` |

**Data formats (DTOs).** Errors keep the team format `{"code", "message", "request_id", "details"}`. Times are UTC, RFC 3339.

<details>
<summary><b>Saga</b>: <code>DELETE /api/v1/users/me</code> (202), <code>GET /api/v1/sagas/{id}</code>, the items of <code>GET /api/v1/admin/sagas</code> and the broker's <code>/v1/sagas</code></summary>

```json
{
  "saga_id": "8eb37a7d-19a4-47d6-b161-a30b1f67fb9c",
  "type": "account-deletion",
  "description": "Deletes a user's account: User Management and Map, two databases",
  "subject": "760675d8-801e-4cb9-be25-3e1941421b49",
  "status": "completed",
  "current_step": null,
  "attempts": 0,
  "started_by": "760675d8-801e-4cb9-be25-3e1941421b49",
  "request_id": "5678e68d-bca0-492a-9aa7-65208b79f7d0",
  "last_error": null,
  "created_at": "2026-11-26T08:20:28.543Z",
  "updated_at": "2026-11-26T08:20:28.763Z",
  "finished_at": "2026-11-26T08:20:28.762Z",
  "steps": [
    {
      "index": 0, "name": "deactivate-account", "service": "user-management", "kind": "compensatable",
      "status": "succeeded", "attempts": 1, "compensation_attempts": 0,
      "replica": "user-management-f0d9dc01d366", "last_error": null,
      "started_at": "2026-11-26T08:20:28.551Z", "finished_at": "2026-11-26T08:20:28.586Z", "compensated_at": null
    }
  ]
}
```

| Field | Values |
| --- | --- |
| `status` | `running`, `compensating`, `completed`, `compensated` (every completed step undone) or `failed` (needs an operator) |
| `steps[]` | five steps: `deactivate-account`, `hide-from-map`, `erase-account`, `purge-map-data`, `leave-guilds` |
| `steps[].kind` | `compensatable`, `pivot` or `retriable` |
| `steps[].status` | `pending`, `running`, `succeeded`, `failed`, `compensating` or `compensated` |
| `steps[].in_doubt` | `true` when a call of the step may have reached its participant without an answer; the saga then compensates that step too before it is `compensated` ([#101](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/101)) |

Request to the broker: `POST /v1/sagas` `{"type": "account-deletion"}` from the gateway, or `{"type": "account-deletion", "user_id": "<uuid>"}` from the operator. The answer also carries the headers `Location` and `X-Saga-Created`.
</details>

<details>
<summary><b>Saga step</b>: the internal routes of User Management and Map (the broker only)</summary>

Request:

```json
{"saga_id": "6d1f6c8e-2b7a-4c55-9a51-0f3e2d1c0b9a", "type": "account-deletion",
 "subject": "3f1c9a52-8a8e-4f0e-9a51-2c4b7d0e6a10", "step": "deactivate-account", "action": "action"}
```

The request also carries `Idempotency-Key`, `X-Service-Name: message-broker` and `X-Gateway-Secret`. `action` is `"action"` or `"compensation"`, and `subject` must be the user in the path.

User Management's answer (`deactivate`, `reactivate`, `erase`):

```json
{"user_id": "3f1c9a52-8a8e-4f0e-9a51-2c4b7d0e6a10", "saga_id": "6d1f6c8e-2b7a-4c55-9a51-0f3e2d1c0b9a",
 "step": "deactivate", "status": "deactivated", "changed": true, "removed": {"refresh_sessions": 2}}
```

Map's answer (`hide`, `unhide`, `purge`):

```json
{"user_id": "3f1c9a52-8a8e-4f0e-9a51-2c4b7d0e6a10", "saga_id": "6d1f6c8e-2b7a-4c55-9a51-0f3e2d1c0b9a",
 "step": "purge", "hidden": true, "changed": true, "removed": {"locations": 1, "proximity_pairs": 2}}
```

Guild's answer (`leave-guilds`, no compensation):

```json
{"user_id": "3f1c9a52-8a8e-4f0e-9a51-2c4b7d0e6a10", "saga_id": "6d1f6c8e-2b7a-4c55-9a51-0f3e2d1c0b9a",
 "step": "leave-guilds", "changed": true, "guild_id": "8cd8ea0f-3538-4cfc-9145-35a5a8a30c79",
 "was_leader": true, "new_leader_id": "00000000-0000-4000-8000-000000000002", "disbanded": false, "cancelled_invites": 0}
```

- `changed: false` means the step had already been applied.
- Guild refuses with `403 SAGA_PARTICIPANT_ONLY`, `422 SUBJECT_MISMATCH` or `422 NO_COMPENSATION`.
- Refusals are `404 USER_NOT_FOUND`, `409 ACCOUNT_DELETED` or `409 ACCOUNT_ACTIVE`, and `422 SUBJECT_MISMATCH`.
- User Management and Map refuse a `deactivate`, `hide` or `erase` that arrives after its saga was compensated with `409 SAGA_COMPENSATED` ([#101](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/101)).
</details>

<details>
<summary><b>Cache</b>: <code>GET /api/v1/admin/cache</code>, <code>/locate</code>, <code>/simulation</code>, <code>DELETE /api/v1/admin/cache</code></summary>

`GET /api/v1/admin/cache`:

```json
{
  "algorithm": "consistent hashing: MD5 of the key, 64-bit ring, virtual nodes",
  "vnodes": 160,
  "nodes": [
    {"node": "cache-1", "address": "cache-1:6379", "up": true, "skipped": false, "keys": 1,
     "ring_share_percent": 35.33, "hits": 309, "misses": 50, "hit_ratio": 0.861, "sets": 48, "errors": 0}
  ],
  "rules": [{"service": "package-registry", "path": "^/api/v1/packages$", "ttl_seconds": 60, "scope": "user"}]
}
```

`GET /api/v1/admin/cache/locate?key=auth:jwks`:

```json
{"key": "auth:jwks", "ring_position": 13832793385622785418, "node": "cache-2", "ttl_seconds": 109}
```

`GET /api/v1/admin/cache/simulation?keys=50000&add=cache-4` (abridged):

```json
{
  "keys": 50000, "vnodes": 160,
  "nodes_before": ["cache-1", "cache-2", "cache-3"],
  "nodes_after": ["cache-1", "cache-2", "cache-3", "cache-4"],
  "ideal_moved_percent": 25.0,
  "consistent_hashing": {
    "moved": {"keys": 12640, "percent": 25.28},
    "distribution_after": {"cache-4": {"keys": 12640, "percent": 25.28}},
    "imbalance_percent": 1.93,
    "imbalance_percent_with_1_point_per_node": 39.34
  },
  "modulo": {"moved": {"keys": 37645, "percent": 75.29}, "distribution_after": {}},
  "redis_cluster_slots": {"moved": {"keys": 12450, "percent": 24.9}, "slots_moved": 4096, "distribution_after": {}}
}
```

`DELETE /api/v1/admin/cache`:

```json
{"flushed": {"cache-1": true, "cache-2": true, "cache-3": true}}
```
</details>

<details>
<summary><b>ETL run and report</b>: <code>GET /v1/runs/{id}</code>, <code>POST /v1/runs</code>, <code>GET /v1/reports/{name}</code> (port 8091)</summary>

Run (`GET /v1/runs` answers `{"runs": [Run]}`):

```json
{
  "run_id": 46, "trigger": "schedule", "status": "succeeded",
  "started_at": "2026-11-26T08:31:47.665Z", "finished_at": "2026-11-26T08:31:48.047Z", "duration_ms": 377,
  "source": {"user_management_db": "postgres:5433", "map_db": "postgres:5433"},
  "extracted": {"users": 13, "battles": 2, "notifications": 23},
  "loaded": {"dim_user": 13, "dim_date": 330, "fact_battle": 2, "fact_map_snapshot": 45},
  "kept": [],
  "errors": {}
}
```

| Field | Values |
| --- | --- |
| `trigger` | `startup`, `schedule` or `manual` |
| `status` | `running`, `succeeded`, `partial` (an extract failed; the tables in `kept` kept their rows) or `failed` |

Report:

```json
{
  "report": "players",
  "description": "Per player: battles, wins, losses, win rate, raid damage, pets, friends, coins",
  "rows": [{"user_id": "00000000-0000-4000-8000-000000000001", "username": "alice", "battles": 2, "wins": 0,
            "losses": 0, "win_rate_percent": null, "raids_joined": 1, "raid_damage": 300, "pets": 2,
            "friends": 1, "global_coins": 200}],
  "generated_at": "2026-11-26T08:31:59.282Z"
}
```

`GET /v1/warehouse` answers `{"schema": "dw", "tables": {"dim_user": 13}, "dimensions": [], "facts": [], "views": [], "reports": [], "last_successful_run": Run}`.
</details>

Cached GETs answer `X-Cache: HIT | MISS | BYPASS`, `X-Cache-Node` and `Age`. Calls between services that the broker answers from the cache carry `X-Broker-Cache`. The steps of the deletion saga:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant GW as Gateway
    participant MB as Broker (coordinator)
    participant UM as User Management
    participant M as Map
    participant G as Guild
    C->>GW: DELETE /api/v1/users/me
    GW->>MB: POST /v1/sagas {type: account-deletion}
    MB-->>GW: 202 saga (stored in SQLite first)
    GW-->>C: 202, Location: /api/v1/sagas/{id}
    MB->>UM: deactivate (sessions revoked)
    Note over MB: auth:revoked:{user} in the cache: the gateway refuses the user's tokens
    MB->>M: hide (on nobody's map)
    MB->>UM: erase (pivot: personal data overwritten)
    MB->>M: purge (retried until it succeeds)
    MB->>G: leave-guilds (retried; a leader hands over, an empty guild is disbanded)
    Note over MB,M: a step refused before the pivot is undone in reverse: unhide, reactivate
```

## Contribution workflow

This section defines the team policy. **Documented rules are not proof that GitHub enforcement is enabled**; owner actions are tracked in [the setup checklist](docs/lab-0-checklist.md).

- `main`: presentation-ready milestones. `dev`: integration. Both are permanent.
- Create task branches from updated `dev`: `<type>/<short-kebab-description>` with an optional `lab-<number>/` segment (for example `<type>/lab-0/<short-kebab-description>`), where type is `feat`, `fix`, `docs`, `test`, `refactor` or `chore`.
- Use Conventional Commits: `docs(battle): define combat contracts`, `chore(submodules): link tamagotchi service`. Write your own contributions from your own account; review shared contracts with the service owners.
- Task PRs target `dev`, use the [PR template](.github/pull_request_template.md), pass **PR policy**, and receive **one teammate approval** on the latest changes. Resolve review discussions before merging. Any changed cross-service contract needs review by an affected owner.
- Squash task PRs into `dev`, then delete the task branch. Release PRs go **`dev` → `main` using a merge commit**, preserving the shared ancestry of the long-lived branches. Do not squash/rebase repeated releases between those branches.
- Protect `main` and `dev`: require PRs, one approval, dismiss stale approvals, resolve conversations and require the `PR policy` check. Block force pushes/deletion. Do not require linear history on `main`, because milestone merges use merge commits. Avoid administrator bypass.
- Bootstrap exception: an empty repository needs one initial setup commit to establish `main`/`dev`. Any subsequent unreviewed bootstrap merge must be explicitly recorded in the PR; it is not the normal contribution workflow.
- PR title: `<type>(<scope>): <imperative summary>`. Description: **Summary**, **Verification**, **Contract impact**, **Checklist**. Explain checks performed; do not claim tests ran when only docs changed.
- This repository's CI runs **PR policy** on every pull request into `main` or `dev`, and the [smoke test](.github/workflows/lab1-smoke.yml) on changes to Compose, the databases, monitoring or Postman. During implementation, target **80% line coverage for business logic**, plus mandatory tests for wallet/pet settlement, authorization, concurrency and failure recovery even if coverage already passes. Each service configures its own test runner and measures coverage locally/CI.
- Tag milestones on `main`: `v0.1.0` for Lab 0, `v0.2.0` for the next pre-1.0 milestone; patch versions for compatible fixes. A public stable API reaches `v1.0.0`; breaking changes after that increase major. Tags represent completed milestones, not unreviewed drafts.
- Keep secrets, `.env`, Firebase service-account keys and dependencies out of Git. Use placeholders in `.env.example`. Individual repos must apply their own `.gitignore` because the parent repo's ignore file does not govern submodule contents.

Private service repositories admit the professor(s), not teammates, as required by the lab. The exceptions are `gateway-service`, `service-discovery`, `message-broker` and `etl-service`, which the whole team works on. Peer review of shared contracts happens in this public repo; the private owner applies the agreed contract in their own README. Do not require an unavailable teammate approval in private repo settings.

<a id="repository-setup-and-lab-0-checklist"></a>

### Repositories and submodules

This repository stores shared documentation, the Compose setup and Git submodule pointers. Each service's source and README are in its own private repository.

| Service path | Repository |
| --- | --- |
| `services/battle-service` | [Ekkusuu/battle-service](https://github.com/Ekkusuu/battle-service) |
| `services/tamagotchi-service` | [Ekkusuu/tamagotchi-service](https://github.com/Ekkusuu/tamagotchi-service) |
| `services/guild-service` | [vikanicologlo/guild-service](https://github.com/vikanicologlo/guild-service) |
| `services/notification-service` | [vikanicologlo/notification-service](https://github.com/vikanicologlo/notification-service) |
| `services/user-management-service` | [MadalinaDev/user-management-service](https://github.com/MadalinaDev/user-management-service) |
| `services/map-service` | [MadalinaDev/map-service](https://github.com/MadalinaDev/map-service) |
| `services/monster-raid-service` | [sabinapopescu/monster-raid-service](https://github.com/sabinapopescu/monster-raid-service) |
| `services/package-registry-service` | [sabinapopescu/package-registry-service](https://github.com/sabinapopescu/package-registry-service) |
| `services/gateway-service` | [MadalinaDev/gateway-service](https://github.com/MadalinaDev/gateway-service) |
| `services/service-discovery` | [MadalinaDev/service-discovery](https://github.com/MadalinaDev/service-discovery) |
| `services/message-broker` | [MadalinaDev/message-broker](https://github.com/MadalinaDev/message-broker) |
| `services/etl-service` | [MadalinaDev/etl-service](https://github.com/MadalinaDev/etl-service) |

Initialize only the private submodules you can access, for example `git submodule update --init services/battle-service` (see [services/README.md](services/README.md)). Submodules pin commits, not the latest remote branch; submit a new pointer update after service changes.

### Project board

Work is tracked in [repository issues](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues); the initial backlog is in [docs/backlog.md](docs/backlog.md). This repository records no GitHub Project URL.

## Lab history

- [docs/lab-history.md](docs/lab-history.md): what each lab added, with the run instructions, image tables and grade mappings of its time.
- [docs/README.md](docs/README.md): an index of `docs/`, saying which files describe the current system.
