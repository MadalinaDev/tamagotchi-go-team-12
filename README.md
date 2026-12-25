# Tamagotchi Go — PAD, Team 12

Lab 0 plans a microservice backend where independently developed pet-care apps share users, creatures, battles, guilds and raids. Each app (a **package**) can define its own care statistics; global services provide interoperability without forcing all packages to use the same hunger/happiness model.

**Status:** architecture and communication-contract proposal for implementation in later labs. The service allocation and technology split below are confirmed; the concrete gameplay constants and API design are the initial baseline for team review. **Lab 1:** all eight services are implemented, published on Docker Hub and started together by [docker-compose.yml](docker-compose.yml). See [Lab 1 — Running the whole system](#lab-1--running-the-whole-system) for the images, requirements, run steps and contract updates. **Lab 4:** a message broker now sits between the gateway and the services and between the services themselves; see [Lab 4 — Message broker](#lab-4--message-broker) and the [architecture](#architecture). **Lab 5:** the databases run on a replicated Patroni cluster with automatic failover, the gateway and the broker share a sharded cache (consistent hashing), an ETL service loads a data warehouse, and account deletion is a saga coordinated by the broker; see [Lab 5 — Sharding and replication](#lab-5--sharding-and-replication).

## Contents

- [Team and service boundaries](#team-and-service-boundaries)
- [Architecture](#architecture)
- [Technologies and trade-offs](#technologies-and-trade-offs)
- [Communication contract](#communication-contract)
- [Game rules and cross-service operations](#game-rules-and-cross-service-operations)
- [Contribution workflow](#contribution-workflow)
- [Lab 5 — Sharding and replication](#lab-5--sharding-and-replication)
- [Lab 4 — Message broker](#lab-4--message-broker)
- [Lab 3 — Scaling up](#lab-3--scaling-up)
- [Lab 3 — Service Discovery, Gateway, User Management and Map](#lab-3--service-discovery-gateway-user-management-and-map)
- [Lab 3 — Sabina's services with replicas](#lab-3--sabinas-services-with-replicas)
- [Lab 3 — Sava's services with replicas](#lab-3--savas-services-with-replicas)
- [Lab 2 — Running through the Gateway](#lab-2--running-through-the-gateway)
- [Lab 3 — Vica's services with replicas](#lab-3--vicas-services-with-replicas)
- [Lab 2 — Vica's services behind the Gateway](#lab-2--vicas-services-behind-the-gateway)
- [Lab 2 — User Management and Map behind the Gateway](#lab-2--user-management-and-map-behind-the-gateway)
- [Lab 1 — Running the whole system](#lab-1--running-the-whole-system)
- [Lab 1 — Running Sava's services](#lab-1--running-savas-services)
- [Lab 1 — Running User Management and Map](#lab-1--running-user-management-and-map)
- [Lab 1 — Running Sabina's services](#lab-1--running-sabinas-services)
- [Lab 1 — Running Vica's services](#lab-1--running-vicas-services)
- [Repository setup and Lab 0 checklist](#repository-setup-and-lab-0-checklist)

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
    SVC -->|"Notification push"| F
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
- **Ports:** only the gateway's 8080 is published for REST, plus Guild's 8083 for the direct WebSocket. All other service ports are `expose:` only. For the demo, the broker (8090), Service Discovery (8089), Prometheus (9090), Loki (3100) and Grafana (3000) are published too, and since Lab 5 the database router (5432 leader, 5433 replicas, 7000 status page, 8008 Patroni API), the warehouse (5434) and the ETL service (8091).
- **Header trust:**
  - The gateway strips every client-supplied `Authorization`, `X-Auth-*`, `X-Service-*` and `X-Gateway-*` header, and injects its own plus `X-Gateway-Secret`.
  - Services trust identity headers only next to that secret, so a forged `X-Auth-User-Id` sent straight to Guild's public port is rejected.
- **Task controls:** the gateway and every service bound each task to 5 s (`504 TASK_TIMEOUT`) and 50 concurrent tasks (`503 TOO_MANY_CONCURRENT_TASKS`, `Retry-After`).

Since Lab 4 every service-to-service call goes through the message broker (HTTP on the same `/internal/...` paths, or gRPC `Broker.Call`), and events become topics as their owners adopt them ([Lab 4 conventions](docs/lab-4-conventions.md), section 6.6).

| Caller / producer | Receiver | Purpose | How (Lab 4) |
| --- | --- | --- | --- |
| Clients | All public service APIs | REST commands and queries; user JWT | Gateway → the broker queue of the service |
| Clients | Guild | WebSocket chat; REST history and tickets | Ticket and negotiation through the gateway, socket direct |
| Clients | Monster Raid | Live raid HP (SSE) | Streamed through the gateway and the broker |
| Map | User Management | Filter friends/enemies and unrelated proximity candidates | Broker, gRPC `Broker.Call` |
| User Management | Package Registry | Verify local-wallet registration and pinned raid reward rules | Broker, gRPC `Broker.Call` |
| Package Registry | User Management, Guild | Validate developer identity and scheduled raid target guild | Broker, HTTP `/internal/...` (gRPC once the owner adds it) |
| Notification | Guild | Resolve the recipient set for raid-start notifications | Broker, HTTP `/internal/...` (gRPC once the owner adds it) |
| Guild | User Management, Package Registry | Verify invitee identity, accepted friendship and shared package | Broker, HTTP `/internal/...` (gRPC once the owner adds it) |
| Guild | Notification | `GuildInvited` | Broker to `/internal/v1/dev/events` today; topic `guild.invited` planned |
| Tamagotchi | Package Registry | Verify registration; retrieve immutable care rules and sprite configuration | Broker, HTTP `/internal/...` (gRPC once the owner adds it) |
| Battle | Tamagotchi, Package Registry, User Management | Reserve pets, snapshot stats/rules, settle pet XP/transfer and global currency | Broker, HTTP `/internal/...` (gRPC once the owner adds it) |
| Monster Raid | Guild, Tamagotchi, Package Registry, User Management | Check membership, reserve primary pets, read rules, settle rewards | Broker, HTTP `/internal/...` (gRPC once the owner adds it) |
| Package Registry | Monster Raid | Activate/cancel a scheduled raid using a versioned definition | Broker to `/internal/v1/dev/raid-events` today; topic `raid.scheduled` planned |
| User Management, Map | Any subscriber | `user.registered`, `friend.*`, `enemy.*`, `users.nearby` | Broker topics, durable, at least once (Map subscribes to `friend.removed`, `enemy.unmarked`) |
| Guild, Battle, Tamagotchi, Monster Raid | Notification | Persist and deliver targeted user notifications | Broker to `/internal/v1/dev/events` today; topics as owners adopt them |

## Technologies and trade-offs

| Services | Language / framework | Storage | Transports |
| --- | --- | --- | --- |
| Battle, Tamagotchi | Go | PostgreSQL | REST/JSON, RabbitMQ |
| Guild, Notification | Go | PostgreSQL | REST/JSON, RabbitMQ; Guild WebSockets; Notification Firebase SDK |
| User Management, Map | TypeScript / NestJS | PostgreSQL; PostGIS extension for Map; Prisma ORM | REST/JSON, RabbitMQ |
| Monster Raid, Package Registry | TypeScript / NestJS | PostgreSQL; Prisma ORM | REST/JSON, RabbitMQ |
| API Gateway | Python | none (stateless; JWKS cached in memory) | REST/JSON in and out, JWT (RS256 via JWKS), SSE pass-through, WebSocket negotiation |

- **TypeScript / NestJS:** typed DTOs, validation and modules fit accounts, maps, raids and package configuration. Prisma simplifies PostgreSQL access across the four NestJS services. It needs more initial structure than a minimal HTTP library; runtime validation is still necessary because TypeScript types disappear at runtime.
- **Go:** single static binary, low memory/startup time and goroutines fit turn-based battle validation, concurrent pet reservation/settlement, guild chat fan-out and notification delivery. Explicit error handling and `database/sql` keep settlement logic auditable. Trade-off is more boilerplate than NestJS modules and a less batteries-included WebSocket/Firebase ecosystem, handled here with explicit reconnect/history and delivery-retry logic. Using exactly these two languages (Go + TypeScript, four services each) satisfies the course requirement against tooling overhead.
- **PostgreSQL:** transactions, unique constraints and row locking protect wallets, pet ownership and concurrent turns. Tamagotchi uses JSONB for different packages' care values, validated against Registry definitions. PostgreSQL per service simplifies tooling, but a single local server shares a failure domain.
- **PostGIS:** indexed geographic distance queries avoid scanning every location. This adds an extension to operate. The six-metre proximity threshold is a gameplay approximation, not a promise of GPS precision.
- **REST / JSON:** inspectable payloads, easy support in both stacks (Go and TypeScript) and immediate responses for turns and reads. More verbose than Protobuf; cross-service HTTP calls need bounded timeouts and cannot provide a distributed database transaction.
- **RabbitMQ:** durable asynchronous notification and scheduling events decouple producers from consumer availability. Adds broker operation, duplicate handling and eventual consistency. Critical reward settlement uses explicit idempotent APIs and a persisted coordinator rather than assuming event delivery is exactly once.
- **WebSockets:** required real-time guild chat without polling. Requires reconnect/history recovery and membership rechecks. Initial battles and raids use REST commands/polling; the assignment does not require a battle WebSocket.
- **Firebase Cloud Messaging:** fulfills the topic's push requirement. Requires a Firebase project, server credentials, client registration/permission and platform configuration (HTTPS and a service worker for web). A successful Firebase send is not proof that a user saw the message; the Notification inbox is durable.

## Communication contract

### Data management and common conventions

Each service is the only writer to its database. Cross-service IDs are references, not cross-database foreign keys. Reads go through the owner API; projections are explicitly non-authoritative. Amounts and XP use non-negative integer units. No floating-point money.

- Public paths start `/api/v1`; internal paths start `/internal/v1`. Each path belongs to the service under which it is listed. Internal routes are not public client APIs.
- Requests and responses are JSON (`application/json`), except `204` responses and WebSocket upgrades. Names are `snake_case`.
- Type notation below: `Id` = UUID string; `Time` = RFC 3339 UTC string; `Int` = signed 32-bit JSON integer; `Long` = JSON integer from 0 through 9,007,199,254,740,991; `Number` = finite JSON number; `Bool` = boolean; `T[]` = array; `T?` = optional field; `T | null` = required nullable field. Other fields are required. Definitions are schemas, not literal JSON.
- `Map<Number>` means an object with string keys and numeric values. For care statistics, keys, limits and interpretation come from the pet's pinned package definition. Unknown stat keys are rejected; global normalization is not performed.
- Public auth uses `Authorization: Bearer <JWT>`, issued by User Management. Validate signature, issuer, audience, expiry and subject locally using its JWKS endpoint. Access tokens last 15 minutes; hashed opaque refresh tokens last seven days and rotate on refresh. Admin status is provisioned administratively, never accepted from registration input. Guild/package roles come from their authoritative service.
- Internal requests use narrowly scoped service credentials. Forwarded user context must be signed/verified, never a freely supplied user-ID header. Authenticate both the service and the initiating user where an action is user-driven. Each endpoint still enforces its listed role.
- Mutating requests require `Idempotency-Key: <UUID>`. Scope keys to caller, method and path; store body hash and original result. Same key/body returns the original result after rechecking authorization; changed body returns `409`. Keep general keys 24 hours; business operation IDs for wallets, matches, raids and pet settlement remain with their ledger permanently. Retries outside the general window must first read resource state.
- Lists accept `limit: Int?` (default 20, range 1–100) and `cursor: string?`, ordered by creation time then ID unless specified. `Page<T> = {items: T[], next_cursor: string | null}`. Cursors are opaque and scoped to the query and caller. Empty lists return `200` with `items: []`.
- Internal calls time out after two seconds, with at most two retries with backoff for safe reads or commands retaining their original key. Unavailable dependencies yield `503`, not invented data or a successful reward. Persisted settlement workers may retry later with backoff and expose pending status.
- Shared errors: `400` malformed JSON, `401` unauthenticated, `403` forbidden, `404` missing resource, `409` state/version/idempotency conflict, `422` invalid field values, `429` throttled, `503` dependency unavailable. `429` and retryable `503` include `Retry-After` seconds. Endpoint tables describe success bodies; common errors apply as appropriate.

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
| `POST /api/v1/friendships` | User | `{recipient_id: Id}` | `201 Friendship` pending; no self/duplicate requests |
| `PUT /api/v1/friendships/{friendship_id}/acceptance` | Recipient | `{}` | `200 Friendship` accepted |
| `DELETE /api/v1/friendships/{friendship_id}` | Either party | None | `204`; decline, cancel or unfriend |
| `GET /api/v1/friendships` | User | Pagination | `200 Page<Friendship>` involving caller |
| `PUT /api/v1/enemies/{user_id}` | User | `{}` | `200 Relationships`; directional marker, no self marker |
| `DELETE /api/v1/enemies/{user_id}` | User | None | `204` |
| `GET /api/v1/relationships` | User | None | `200 Relationships` for self |
| `GET /api/v1/wallets` | User | None | `200 {wallets: Wallet[]}` for self |
| `GET /api/v1/wallet-entries` | User | Pagination; `currency: "global" \| "local"?`, `package_id: Id?` | `200 Page<WalletEntry>` for self |
| `GET /internal/v1/users/{user_id}` | Guild, Registry, Battle, Map | None | `200 User` |
| `GET /internal/v1/users/{user_id}/relationships` | Map, Guild | None | `200 Relationships` |
| `POST /internal/v1/wallets/settlements` | Battle or Raid | `CurrencySettlement` | `200 WalletResult`; same operation is applied once |
| `POST /internal/v1/wallets/local-operations` | Trusted package backend | `{operation_id: Id, package_id: Id, user_id: Id, delta: Int, reason: string}` | `200 WalletResult`; caller bound to package and registered user; insufficient funds `409` |

Friends and enemies are mutually exclusive for a given user's view: marking an accepted friend as enemy requires removing the friendship first (`409` otherwise). Accepting a friendship while either side marks the other as enemy also returns `409`. Enemy marking is not a block and does not prevent combat. A global wallet starts at zero. A local wallet is lazily created after verifying Registry registration. For battle settlement, `recipient_ids` contains only `winner_id`, `rules_version` is 1 and definition fields are null; validate the version-1 constants below. For raids, winner/loser and rules_version are null, penalty is zero, and definition fields reference the immutable Registry reward policy. Only Battle can submit battle operations and only Raid can submit raid operations. Recipient IDs must be unique and authenticated coordinator input; ordinary users cannot call settlement. Atomically credit all recipients and debit `min(loser_balance, loser_penalty)`; balances never become negative. Unique `(source_kind, source_id)` prevents a second settlement even with a different operation ID.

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
| `POST /api/v1/guilds/{guild_id}/chat-tickets` | Member | `{}` | `201 {ticket: string, expires_at: Time}`; single-use, 30 seconds |
| `GET /api/v1/guilds/{guild_id}/ws` | Ticket holder | Query `ticket: string` | `101` WebSocket upgrade |
| `GET /internal/v1/guilds/{guild_id}/members/{user_id}` | Raid | None | `200 Member`; absent membership `404` |
| `GET /internal/v1/guilds/{guild_id}` | Registry, Raid | None | `200 Guild`; verify target guild exists |

One guild per user; unique case-insensitive guild name, 3–50 characters, at most 100 members (acceptance beyond capacity returns `409`). A guild has exactly one leader. Channel is the guild itself for Lab 0's initial design. Socket messages use JSON:

| Direction / type | Fields | Result |
| --- | --- | --- |
| Client `chat.send` | `{type: "chat.send", client_message_id: Id, text: string}` | Text 1–2000 characters; guild and author derived from verified connection |
| Server `chat.ack` | `{type: "chat.ack", client_message_id: Id, message_id: Id}` | Sent only after persistence |
| Server `chat.message` | `{type: "chat.message", message: Message}` | Broadcast to current guild members |
| Server `chat.error` | `{type: "chat.error", client_message_id: Id \| null, error: Error}` | No message broadcast on failure |

Unique `(author_id, client_message_id)` prevents duplicate sends; different text with reused ID is a conflict. Recheck membership on every send and before delivery; removal/disband closes access immediately. Heartbeat every 30 seconds; two missed pong responses close the socket. Auth expiry closes with `1008`, normal closure uses `1000`. Reconnect with a new ticket and REST `after_message_id`; deleted/nonexistent anchor returns `404`, never silently skips history. Redact ticket query strings from logs. Multi-instance deployment will need per-instance fan-out so every connected member receives persisted messages.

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

Latitude is −90..90, longitude −180..180, accuracy is positive. Accept only strictly newer updates, at most 30 seconds in the future and 120 seconds old. Invalid time/coordinates return `422`. Locations become stale after 120 seconds and are omitted, including friends/enemies. "Always visible" means no distance cutoff for friends/enemies with a fresh shared location, not fabricated or indefinitely retained coordinates. Friends/enemies can still be returned if the caller has no fresh location; their `distance_m` is then null. Unknown users require fresh locations for both parties and distance ≤6 m. Return at most 500 users, prioritizing relationships then nearest strangers; an implementation needing more must version this contract with map tiling/pagination.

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

RabbitMQ uses a durable topic exchange `tamagotchi.events.v1`, persistent JSON messages, publisher confirms and manual acknowledgements. Each subscribing service has its own durable queue; replicas of that service compete on that queue. Transactional outbox rows are committed with business state. Consumers save inbox deduplication and their local effects in one transaction before acknowledging. Publisher retries retain the same event ID.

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

| Type / routing key | Producer | Consumer queue | Notification recipient / effect |
| --- | --- | --- | --- |
| `FriendRequested` / `friend.requested` | User Management | `notification.events.v1` | Recipient |
| `UsersNearby` / `users.nearby` | Map | `notification.events.v1` | Exactly the two distinct sorted user IDs |
| `GuildInvited` / `guild.invited` | Guild | `notification.events.v1` | Invitee |
| `BattleRequested` / `battle.requested` | Battle | `notification.events.v1` | Opponent |
| `BattleCompleted` / `battle.completed` | Battle | `notification.events.v1` | Winner and loser; only after settlement |
| `PetActivityStarted` / `pet.activity-started` | Tamagotchi | `notification.events.v1` | Distinct pet owners; reservation successfully committed |
| `PetTransferred` / `pet.transferred` | Tamagotchi | `notification.events.v1` | Previous and new owner |
| `RaidActivationRequested` / `raid.activation-requested` | Registry | `raid.scheduling.v1` | Create a raid once per schedule |
| `RaidCancellationRequested` / `raid.cancellation-requested` | Registry | `raid.scheduling.v1` | Record tombstone or cancel active raid and release pets |
| `RaidStarted` / `raid.started` | Raid | `notification.events.v1` | Guild member snapshot resolved through Guild (internal API below) |
| `RaidFinished` / `raid.finished` | Raid | `notification.events.v1` | Recorded participants |

Additional internal endpoint owned by Guild: `GET /internal/v1/guilds/{guild_id}/members`, authorized to Notification, returns `200 {members: Member[]}`. Guilds are capped at 100 members, making this a bounded response. Resolve `RaidStarted` recipients once when processing the event and persist that recipient set; if the guild no longer exists, record the event as handled with no recipients. Dependency outages retry rather than treating membership as empty.

`version` is 1. `correlation_id` is the principal resource ID (battle, raid, schedule, friendship, encounter, invite or pet activity/operation). Producer and type must match the table; consumers reject invalid schemas/IDs. Exchange permissions limit publishers and subscriptions. New optional fields are backward-compatible; changed semantics/removed fields require a new major event version. Schema-invalid or conflicting messages go to the consumer's dead-letter queue. Transient failures retry after 1, 5 and 30 seconds, then go to `<queue>.dlq` for inspection/replay with unchanged IDs. Business IDs also deduplicate where a duplicate event could be generated with a new event ID. Delivery order is not assumed; schedule revisions/tombstones handle cancellation before activation.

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
- Lab 0 verification is documentation/contract review, link checks and PR-policy CI. There is no runnable-service coverage claim. During implementation, target **80% line coverage for business logic**, plus mandatory tests for wallet/pet settlement, authorization, concurrency and failure recovery even if coverage already passes. Each service configures its own test runner and measures coverage locally/CI.
- Tag milestones on `main`: `v0.1.0` for Lab 0, `v0.2.0` for the next pre-1.0 milestone; patch versions for compatible fixes. A public stable API reaches `v1.0.0`; breaking changes after that increase major. Tags represent completed milestones, not unreviewed drafts.
- Keep secrets, `.env`, Firebase service-account keys and dependencies out of Git. Use placeholders in `.env.example`. Individual repos must apply their own `.gitignore` because the parent repo's ignore file does not govern submodule contents.

Private repos admit the professor(s), not teammates, as required by the lab. Peer review of shared contracts happens in this public repo; the private owner applies the agreed contract in their own README. Do not require an unavailable teammate approval in private repo settings.

## Lab 5 — Sharding and replication

Lab 5 adds the data layer. The team contract is [docs/lab-5-conventions.md](docs/lab-5-conventions.md). The endpoints, data formats and verification of Mădălina's parts are in [docs/lab-5-contract-madalina.md](docs/lab-5-contract-madalina.md), Sabina's in [docs/lab-5-contract-sabina.md](docs/lab-5-contract-sabina.md), Vica's in [docs/lab-5-contract-vica.md](docs/lab-5-contract-vica.md), Sava's in [docs/lab-5-contract-sava.md](docs/lab-5-contract-sava.md), and the walk-through for the demo is [docs/lab-5-demo.md](docs/lab-5-demo.md).

| Grade | What | Where |
| --- | --- | --- |
| 2–3 | The architecture diagram and system map show the forgotten components and the cache, the data warehouse and the ETL service | [Architecture](#architecture), [system map](docs/diagrams/system-map.html) |
| 4 | A data warehouse (Postgres, star schema `dw`) and an ETL service that loads it from every database every 60 s | `warehouse`, [MadalinaDev/etl-service](https://github.com/MadalinaDev/etl-service) |
| 5 | Replication with automatic failover: Patroni, one leader and two replicas (one synchronous), etcd, and the router `postgres` | [db/ha](db/ha), [conventions §3](docs/lab-5-conventions.md#3-the-database-cluster-replication-and-failover-grade-5) |
| 6 | Cache: common GETs, verified tokens and JWKS in the gateway, user lookups in the broker | [conventions §4](docs/lab-5-conventions.md#4-the-cache-grades-6-and-7) |
| 7 | Three Redis nodes sharded by consistent hashing; research and comparison with Redis Cluster | [docs/lab-5-consistent-hashing.md](docs/lab-5-consistent-hashing.md) |
| 8–9 | Account deletion as a saga coordinated by the message broker, with compensations, instead of 2PC | [conventions §6](docs/lab-5-conventions.md#6-distributed-transactions-the-account-deletion-saga-grades-8-and-9) |
| 10 | Postman, diagrams, Docker Hub `0.6.0`, and the endpoints and data formats below | [postman/lab-5.postman_collection.json](postman/lab-5.postman_collection.json) |

**What runs (new in Compose):**

- **The database cluster:**
  - `etcd`;
  - `pg-1`, `pg-2`, `pg-3` (`madalina060504/tamagotchi-postgres-ha:0.6.1`, multi-arch);
  - the router `postgres` (HAProxy: 5432 leader, 5433 replicas, 7000 stats, 8008 Patroni API).
- **The cache:** `cache-1`, `cache-2`, `cache-3` (Redis 7.4).
- **The warehouse:** `warehouse` (Postgres 16, port 5434).
- **The ETL service:** `etl-service` (`madalina060504/tamagotchi-etl-service:0.6.0`, port 8091).
- **New versions:** the gateway, the message broker, User Management, Map, Guild, Notification, Battle and Tamagotchi are `0.6.0`; Monster Raid and Package Registry are `0.6.1`. The other images are unchanged.
- **During a database failover** User Management, Map, Monster Raid, Package Registry, Guild, Notification, Battle and Tamagotchi answer `503 DEPENDENCY_UNAVAILABLE` with `Retry-After: 2` while their database is unreachable (conventions section 3.3), which the broker does not count against the replica.

**Docker Hub images** (everything the stack runs). Every image is public and pinned to a version, and each one's `latest` is the same build.

| Service | Owner | Image | Source |
| --- | --- | --- | --- |
| API Gateway | Mădălina | [`madalina060504/tamagotchi-gateway-service:0.6.0`](https://hub.docker.com/r/madalina060504/tamagotchi-gateway-service) | [MadalinaDev/gateway-service](https://github.com/MadalinaDev/gateway-service) |
| Message Broker | Mădălina | [`madalina060504/tamagotchi-message-broker:0.6.0`](https://hub.docker.com/r/madalina060504/tamagotchi-message-broker) | [MadalinaDev/message-broker](https://github.com/MadalinaDev/message-broker) |
| Service Discovery | Mădălina | [`madalina060504/tamagotchi-service-discovery:0.5.0`](https://hub.docker.com/r/madalina060504/tamagotchi-service-discovery) | [MadalinaDev/service-discovery](https://github.com/MadalinaDev/service-discovery) |
| User Management | Mădălina | [`madalina060504/tamagotchi-user-management-service:0.6.0`](https://hub.docker.com/r/madalina060504/tamagotchi-user-management-service) | [MadalinaDev/user-management-service](https://github.com/MadalinaDev/user-management-service) |
| Map | Mădălina | [`madalina060504/tamagotchi-map-service:0.6.0`](https://hub.docker.com/r/madalina060504/tamagotchi-map-service) | [MadalinaDev/map-service](https://github.com/MadalinaDev/map-service) |
| ETL service | Mădălina | [`madalina060504/tamagotchi-etl-service:0.6.0`](https://hub.docker.com/r/madalina060504/tamagotchi-etl-service) | [MadalinaDev/etl-service](https://github.com/MadalinaDev/etl-service) |
| Database nodes `pg-1..3` (Postgres + PostGIS + Patroni) | Mădălina | [`madalina060504/tamagotchi-postgres-ha:0.6.1`](https://hub.docker.com/r/madalina060504/tamagotchi-postgres-ha) | this repository, [db/ha](db/ha) |
| Battle | Sava | [`ekkusuu/tamagotchi-battle-service:0.6.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-battle-service) | [Ekkusuu/battle-service](https://github.com/Ekkusuu/battle-service) |
| Tamagotchi | Sava | [`ekkusuu/tamagotchi-tamagotchi-service:0.6.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-tamagotchi-service) | [Ekkusuu/tamagotchi-service](https://github.com/Ekkusuu/tamagotchi-service) |
| Guild | Vica | [`nikvnln/tamagotchi-guild-service:0.6.0`](https://hub.docker.com/r/nikvnln/tamagotchi-guild-service) | [vikanicologlo/guild-service](https://github.com/vikanicologlo/guild-service) |
| Notification | Vica | [`nikvnln/tamagotchi-notification-service:0.6.0`](https://hub.docker.com/r/nikvnln/tamagotchi-notification-service) | [vikanicologlo/notification-service](https://github.com/vikanicologlo/notification-service) |
| Monster Raid | Sabina | [`sabinapopescu/tamagotchi-monster-raid-service:0.6.1`](https://hub.docker.com/r/sabinapopescu/tamagotchi-monster-raid-service) | [sabinapopescu/monster-raid-service](https://github.com/sabinapopescu/monster-raid-service) |
| Package Registry | Sabina | [`sabinapopescu/tamagotchi-package-registry-service:0.6.1`](https://hub.docker.com/r/sabinapopescu/tamagotchi-package-registry-service) | [sabinapopescu/package-registry-service](https://github.com/sabinapopescu/package-registry-service) |

Infrastructure, public upstream images:
- [`haproxy:3.0.5-alpine`](https://hub.docker.com/_/haproxy): the database router `postgres`;
- [`quay.io/coreos/etcd:v3.5.17`](https://quay.io/repository/coreos/etcd);
- [`redis:7.4.1-alpine`](https://hub.docker.com/_/redis): the cache;
- [`postgres:16.14-alpine`](https://hub.docker.com/_/postgres): the warehouse;
- [`prom/prometheus:v2.55.1`](https://hub.docker.com/r/prom/prometheus);
- [`grafana/loki:3.3.2`](https://hub.docker.com/r/grafana/loki);
- [`grafana/alloy:v1.5.1`](https://hub.docker.com/r/grafana/alloy);
- [`grafana/grafana:11.4.0`](https://hub.docker.com/r/grafana/grafana);
- [`alpine/socat:1.8.1.3`](https://hub.docker.com/r/alpine/socat): `guild-ws`.

**New endpoints** (the data formats follow the table):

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
| `steps[]` | four steps: `deactivate-account`, `hide-from-map`, `erase-account`, `purge-map-data` |
| `steps[].kind` | `compensatable`, `pivot` or `retriable` |
| `steps[].status` | `pending`, `running`, `succeeded`, `failed`, `compensating` or `compensated` |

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

- `changed: false` means the step had already been applied.
- Refusals are `404 USER_NOT_FOUND`, `409 ACCOUNT_DELETED` or `409 ACCOUNT_ACTIVE`, and `422 SUBJECT_MISMATCH`.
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
    C->>GW: DELETE /api/v1/users/me
    GW->>MB: POST /v1/sagas {type: account-deletion}
    MB-->>GW: 202 saga (stored in SQLite first)
    GW-->>C: 202, Location: /api/v1/sagas/{id}
    MB->>UM: deactivate (sessions revoked)
    Note over MB: auth:revoked:{user} in the cache: the gateway refuses the user's tokens
    MB->>M: hide (on nobody's map)
    MB->>UM: erase (pivot: personal data overwritten)
    MB->>M: purge (retried until it succeeds)
    Note over MB,M: a step refused before the pivot is undone in reverse: unhide, reactivate
```

Run and look:

```sh
docker compose up -d --wait
curl -s localhost:8008/cluster                 # the Patroni cluster: leader, synchronous standby, replica
curl -s localhost:8091/v1/runs?limit=1         # the ETL's last run: rows read from the replicas and loaded
# Grafana http://localhost:3000: "database cluster, cache, sagas and warehouse (Lab 5)"
set -a; . ./.env; set +a                       # loads the tokens the collections need
npx newman run postman/lab-5.postman_collection.json \
  --env-var etl_admin_token=$ETL_ADMIN_TOKEN --env-var broker_admin_token=$BROKER_ADMIN_TOKEN \
  --env-var map_service_token=$MAP_SERVICE_TOKEN
docker compose stop <leader>                   # failover: a replica takes over in about 2 s
```

The `.env` file needs six new values: `REPLICATION_PASSWORD`, `PATRONI_API_PASSWORD`, `ETL_DB_PASSWORD`, `WAREHOUSE_DB_PASSWORD`, `WAREHOUSE_READER_PASSWORD` and `ETL_ADMIN_TOKEN` (see [.env.example](.env.example)). The databases start empty on the new cluster; the old `pgdata` volume of Labs 1–4 is no longer used.

## Lab 4 — Message broker

Lab 4 puts a message broker between the gateway and the services and between the services. The team contract is [docs/lab-4-conventions.md](docs/lab-4-conventions.md); what Mădălina's parts implement and how they were verified is in [docs/lab-4-contract-madalina.md](docs/lab-4-contract-madalina.md).

- **Message broker** ([MadalinaDev/message-broker](https://github.com/MadalinaDev/message-broker), Python, `0.5.0`, ports 8090 and 50051):
  - a queue per service for the gateway's requests;
  - service-to-service calls over HTTP and gRPC;
  - least-loaded routing, a circuit breaker per replica and rerouting to another replica;
  - topics with durable queues, a dead-letter channel and thread-per-request.
- **Gateway `0.5.0`:** routes through the broker, serves no `/internal` route, exports `/metrics`, and lets admins download every container's logs (`GET /api/v1/admin/logs`).
- **Service Discovery `0.5.0`:** registrations carry `grpc_port` and `topics`; `/metrics` exports every replica's load.
- **User Management and Map `0.5.0`:** they call each other over gRPC through the broker, publish their outbox events on topics, and Map subscribes to `friend.removed` and `enemy.unmarked`.
- **Monster Raid and Package Registry `0.5.0`** ([Sabina's Lab 4 notes](docs/lab-4-contract-sabina.md)): gRPC through the broker both ways. Package Registry publishes raid activations and cancellations from its outbox, and Monster Raid creates and cancels raids from those topics and publishes `raid.started` and `raid.finished`.
- **Guild and Notification `0.5.0`** ([Vica's Lab 4 notes](docs/lab-4-contract-vica.md)): gRPC through the broker both ways. Guild publishes `guild.invited` from its outbox; Notification subscribes to `friend.requested`, `users.nearby`, `guild.invited`, `raid.started` and `raid.finished` and turns them into inbox entries.
- **Monitoring:** Prometheus, Loki with Grafana Alloy, and Grafana with a provisioned dashboard.

Run and look:

```sh
docker compose up -d --wait
curl http://localhost:8090/v1/queues          # every service's queue and replicas (load, in flight, breaker)
curl http://localhost:8090/v1/topics          # topics, subscribers and counters
curl http://localhost:8090/v1/dead-letters    # the dead-letter channel
curl http://localhost:8089/v1/services        # replicas with grpc_port and topics
# Grafana: http://localhost:3000 · Prometheus: http://localhost:9090
set -a; . ./.env; set +a                       # loads the tokens the collections need
npx newman run postman/lab-4-broker.postman_collection.json \
  --env-var broker_admin_token=$BROKER_ADMIN_TOKEN --env-var map_service_token=$MAP_SERVICE_TOKEN
```

## Lab 3 — Scaling up

Lab 3 runs every service as 2–3 replicas that register with a new Service
Discovery service. The Gateway spreads requests over them with round robin,
every caller has a circuit breaker, every component serves `GET /status` and
writes JSON logs, and Service Discovery alerts the team when a replica's load
becomes critical. The rules every owner implements, and the shared tasks
still to assign, are in [docs/lab-3-conventions.md](docs/lab-3-conventions.md).
The Service Discovery repository is the one exception to the private-repo
rule above: the lab asks to invite the professor and all teammates.

## Lab 3 — Service Discovery, Gateway, User Management and Map

Service Discovery `0.4.1`, the Gateway `0.4.0` and User Management and Map `0.4.0` follow the [Lab 3 conventions](docs/lab-3-conventions.md) (#56). The details and what was verified are in [Mădălina's Lab 3 contract notes](docs/lab-3-contract-madalina.md).

- **Service Discovery** ([MadalinaDev/service-discovery](https://github.com/MadalinaDev/service-discovery), port 8089):
  - registration with heartbeats, a TTL and Gateway evictions;
  - `GET /status` polls of every replica every 5 s, with high/critical load and down alerts to Discord or Telegram (`ALERT_*` in `.env`).
- **Gateway** (gateway-service#10): round-robin over the registered replicas of each service, and a circuit breaker per replica. 3 failures within 17.5 s evict the replica from Service Discovery. Services that do not register yet keep their configured URL.
- **Replicas.** User Management and Map run as two replicas. Guild, Notification, Monster Raid and Package Registry now register with the merged contract (`DISCOVERY_API=v56`).

Run and look:

```sh
docker compose up -d --wait
curl http://localhost:8089/v1/services          # every registered replica, with health and load
curl http://localhost:8080/status               # the Gateway's routing table and breakers
docker compose up -d --scale user-management-service=3
docker compose logs -f gateway-service          # access lines name the replica that answered
```

## Lab 3 — Sabina's services with replicas

Monster Raid and Package Registry `0.4.0` follow the Lab 3 conventions (CPR #55 / #56; both Service Discovery drafts are supported through `DISCOVERY_API`). The details and what was verified are in the [Lab 3 contract notes](docs/lab-3-contract-sabina.md).

**What changed:**

- **`GET /health` and `GET /status`** on every replica: load, database check, breaker states (no secret, not counted by the task limit).
- **Structured JSON logs** with `service`, `instance_id`, `event` and `request_id`; `X-Request-Id` is forwarded on every outgoing call.
- **Service Discovery.** Each replica registers after it listens, sends heartbeats, waits out an eviction cooldown and deregisters on `SIGTERM`. Until Service Discovery answers, registration retries with backoff and requests are served normally.
- **Circuit breaker** per dependency: 3 failures in 17.5 s open it for 17.5 s (`503 DEPENDENCY_UNAVAILABLE` with `Retry-After`), then one trial call.
- **Replicas: 2 each.**
  - Monster Raid's live HP stream gets the attacks of every replica through Postgres `LISTEN`/`NOTIFY`.
  - Package Registry keeps all state in Postgres; its seed runs once, under table locks.

**Show it** (after `docker compose up -d --wait`):

```sh
docker compose ps monster-raid-service package-registry-service    # two replicas each
docker compose exec monster-raid-service node -e "fetch('http://127.0.0.1:8087/status').then(r=>r.text()).then(console.log)"
docker compose logs monster-raid-service | grep '"event":"live.listening"'
```

## Lab 3 — Sava's services with replicas

Battle and Tamagotchi `0.4.0` follow the [Lab 3 conventions](docs/lab-3-conventions.md) (#56). The details and what was verified are in [Sava's Lab 3 contract notes](docs/lab-3-contract-sava.md).

**What changed:**

- **`GET /status`** on every replica with the section 4 body: load counters, database check, breaker states. It needs no secret and the task limit does not count it.
- **Structured JSON logs** with `service`, `instance_id`, `event` and `request_id`; `X-Request-Id` is forwarded on every outgoing call.
- **Service Discovery.** Each replica registers after it listens (`POST /v1/instances`, Bearer `DISCOVERY_TOKEN`), sends heartbeats, waits out an eviction quarantine and deregisters on `SIGTERM`. Until Service Discovery answers, registration retries with backoff and requests are served normally.
- **Circuit breaker** per dependency: 3 failures (transport error, timeout or `5xx`) in 17.5 s open it for 17.5 s (`503 DEPENDENCY_UNAVAILABLE`), then one trial call.
- **Replicas: 2 each.**
  - Battle's turn timeouts, challenge expiry and preparation are claimed with `FOR UPDATE SKIP LOCKED` and a lease, so only one replica applies each.
  - Tamagotchi keeps reservations, settlement and idempotency records in Postgres.
  - Seeding runs under `pg_advisory_xact_lock`, and each replica's pool is capped by `DB_POOL_SIZE` (5).

**Show it** (after `docker compose up -d --wait`):

```sh
docker compose ps battle-service tamagotchi-service          # two replicas each
curl -s http://localhost:8089/v1/services/battle/instances   # both registered, health and load
docker compose exec battle-service wget -qO- http://127.0.0.1:8081/status
```

## Lab 2 — Running through the Gateway

Lab 2 puts the Python Gateway in front of every REST call: port **8080** is the
only REST entry point. The Gateway validates `Authorization: Bearer <JWT>`
(User Management RS256 via JWKS), strips it, and forwards trusted identity
headers plus `X-Gateway-Secret`. Migrated services (`Battle`, `Tamagotchi`
`0.3.0` with `AUTH_MODE=gateway`; `Monster Raid`, `Package Registry` `0.3.1`;
`Guild`, `Notification`, `User Management`, `Map` `0.3.0`)
trust only those headers, call each other only through the Gateway, and have
a 5 s task timeout and a 50-task concurrency limit; their REST ports are
internal-only.
The full rules are in [docs/lab-2-conventions.md](docs/lab-2-conventions.md).

Sava's part is done and verified: Gateway ([MadalinaDev/gateway-service](https://github.com/MadalinaDev/gateway-service),
Sava's Battle/Tamagotchi routes), Battle and Tamagotchi `0.3.0` images
(`ekkusuu/tamagotchi-battle-service:0.3.0`,
`ekkusuu/tamagotchi-tamagotchi-service:0.3.0`, both + `latest`), full combat
engine and pet reservation/settlement, CI publishing on merge to `main`.

Sabina's part is done and verified: the Gateway's Monster Raid and Package
Registry routes and its task-limit middleware (MadalinaDev/gateway-service#3,
connection-pool fix in #5), Monster Raid and Package Registry `0.3.1`
(`sabinapopescu/tamagotchi-monster-raid-service:0.3.1`,
`sabinapopescu/tamagotchi-package-registry-service:0.3.1`, both + `latest`),
live raid HP over SSE through the Gateway, the Package Registry seed, and CI
publishing on merge to `main`. Both services call Guild, Tamagotchi, User
Management and each other through the Gateway, with no mocks left (details in
[docs/lab-2-contract-sabina.md](docs/lab-2-contract-sabina.md)).

Run and verify (`.env` needs the Lab 2 tokens/secrets from `.env.example`):

```sh
docker compose up -d --wait
curl http://localhost:8080/health
set -a; . ./.env; set +a                       # loads the tokens the collections need
npx newman run postman/battle-service.postman_collection.json
npx newman run postman/tamagotchi-service.postman_collection.json
npx newman run postman/monster-raid-service.postman_collection.json --env-var "service_token=$RAID_SERVICE_TOKEN"
npx newman run postman/package-registry-service.postman_collection.json --env-var "service_token=$REGISTRY_SERVICE_TOKEN"
```

Both collections log in as the seeded users (`alice@example.com` /
`password123`, seeded by User Management) and exercise CRUD plus the
challenge/decline and selection flows through the Gateway. Full battle
accept → settlement relies on the convention packages and registrations that
Package Registry `0.3.1` seeds (`SEED_ON_START=true`); Guild chat tickets
are served by Guild `0.3.0`.

## Lab 3 — Vica's services with replicas

Guild and Notification `0.4.1` follow the Lab 3 conventions (CPR #55 / #56; both Service Discovery drafts are supported through `DISCOVERY_API`). The details and what was verified are in the [Lab 3 contract notes](docs/lab-3-contract-vica.md).

**What changed:**

- **`GET /status`** on every replica: load, database check, breaker states (no secret, not counted by the task limit).
- **Structured JSON logs** with `service`, `instance_id`, `event` and `request_id`; `X-Request-Id` is forwarded on every outgoing call.
- **Service Discovery.** Each replica registers after it listens, sends heartbeats and deregisters on `SIGTERM`. Until Service Discovery answers, registration retries with backoff and requests are served normally.
- **Circuit breaker** per dependency: 3 failures in 17.5 s open it for 17.5 s (`503 DEPENDENCY_UNAVAILABLE`), then one trial call.
- **Replicas: 2 each.**
  - Guild's chat tickets are in the database, and chat events reach every replica through Postgres `LISTEN`/`NOTIFY`, so a message sent to any replica reaches every socket.
  - Guild replicas have no host port. A small `guild-ws` proxy (`alpine/socat`) publishes `8083` and hands each connection to a Guild replica, so the `ws://localhost:8083` that the gateway hands out always works.
  - Notification keeps all state in the database.

**Show it** (after `docker compose up -d --wait`):

```sh
docker compose ps guild-service notification-service    # two replicas each
curl -s localhost:8083/status                            # instance_id, load, breakers
docker compose logs guild-service | grep '"event":"chat.listening"'
```

## Lab 2 — Vica's services behind the Gateway

Guild and Notification `0.3.0` follow the [Lab 2 conventions](docs/lab-2-conventions.md). The details and what was verified are in the [Lab 2 contract notes](docs/lab-2-contract-vica.md).

**Images (public, `0.3.0` + `latest`, linux/amd64 and linux/arm64), published by each repository's CI on merge to `main`:**

- [`nikvnln/tamagotchi-guild-service:0.3.0`](https://hub.docker.com/r/nikvnln/tamagotchi-guild-service)
- [`nikvnln/tamagotchi-notification-service:0.3.0`](https://hub.docker.com/r/nikvnln/tamagotchi-notification-service)

**What changed:**

- **Gateway headers.** Both services accept REST only from the gateway: `X-Auth-User-Id` / `X-Auth-Roles` or `X-Service-Name`, together with `X-Gateway-Secret`. `X-Mock-User-Id` is gone.
- **Ports.** Notification is `expose:` only. Guild publishes 8083 solely for the direct chat WebSocket.
- **Calls through the gateway.** Outgoing calls use the service token and are all real in the compose file (`USE_MOCKS=false`): Guild → User Management, Guild → Package Registry, Guild → Notification (`GuildInvited`) and Notification → Guild.
- **WebSocket chat (grade 7).**
  1. `POST /api/v1/guilds/{id}/chat-tickets` through the gateway gives a single-use 30 s ticket.
  2. `GET /api/v1/guilds/{id}/ws?ticket=...` at the gateway returns `{"ws_url": "ws://localhost:8083/..."}`.
  3. The client connects to Guild directly and exchanges `chat.send` / `chat.ack` / `chat.message` / `chat.error`.
- **Task controls (grade 8).** 5 s deadline (`504 TASK_TIMEOUT`) and 50 concurrent tasks (`503 TOO_MANY_CONCURRENT_TASKS`, `Retry-After: 1`) in both services.

**Verify** (after `docker compose up -d --wait`). `service_token` can be any `*_SERVICE_TOKEN` value from `.env`:

```sh
set -a; . ./.env; set +a                       # loads the tokens the collections need
npx newman run postman/guild-service.postman_collection.json -e postman/local.postman_environment.json --env-var service_token=$GUILD_SERVICE_TOKEN
npx newman run postman/notification-service.postman_collection.json -e postman/local.postman_environment.json --env-var service_token=$NOTIFICATION_SERVICE_TOKEN
```

## Lab 2 — User Management and Map behind the Gateway

Mădălina's User Management and Map `0.3.0` follow the [Lab 2 conventions](docs/lab-2-conventions.md). The details and what was verified are in the [Lab 2 contract notes](docs/lab-2-contract-madalina.md).

**Images (public, `0.3.0` + `latest`), published by each repository's CI on merge to `main`:**

- [`madalina060504/tamagotchi-user-management-service:0.3.0`](https://hub.docker.com/r/madalina060504/tamagotchi-user-management-service)
- [`madalina060504/tamagotchi-map-service:0.3.0`](https://hub.docker.com/r/madalina060504/tamagotchi-map-service)

**What changed:**

- **Gateway headers.** Both services accept REST only from the gateway: `X-Auth-User-Id` (or `X-Service-Name` on User Management's internal routes), together with `X-Gateway-Secret`. `X-Mock-User-Id` is gone. Only `/health` and User Management's JWKS, which the gateway fetches directly, skip the secret.
- **Ports.** Both are `expose:` only.
- **Calls through the gateway.** Outgoing calls use the service token and are real in the compose file (`USE_MOCKS=false`): Map → User Management and User Management → Package Registry.
- **Roles in the access token (grade 10).** Tokens carry `roles` (`["admin"]` for the global admin, `[]` otherwise), which the gateway forwards as `X-Auth-Roles`. The gateway's interim `GATEWAY_ADMIN_USER_IDS` bridge is no longer needed for the seeded admin.
- **Live nearby users over SSE (grade 7).** `GET /api/v1/map/stream` goes through the gateway and pushes the caller's visible users whenever they change (`users`, `error` and `ping` events).
- **Task controls (grade 8).** 5 s deadline (`504 TASK_TIMEOUT`) and 50 concurrent tasks (`503 TOO_MANY_CONCURRENT_TASKS`, `Retry-After: 1`) in both services. The SSE stream is exempt.

**Verify** (after `docker compose up -d --wait`). The service tokens are the `MAP_SERVICE_TOKEN` and `BATTLE_SERVICE_TOKEN` values from `.env`:

```sh
set -a; . ./.env; set +a                       # loads the tokens the collections need
npx newman run postman/user-management-service.postman_collection.json -e postman/local.postman_environment.json \
  --env-var map_service_token=$MAP_SERVICE_TOKEN --env-var battle_service_token=$BATTLE_SERVICE_TOKEN
npx newman run postman/map-service.postman_collection.json -e postman/local.postman_environment.json
curl -N http://localhost:8080/api/v1/map/stream -H "Authorization: Bearer <access token from POST /api/v1/auth/login>"
```

## Lab 1 — Running the whole system

All eight services are published on Docker Hub and started together by one Compose file. This section is the entry point for Lab 1. The owner sections below give per-service details.

### Docker Hub images

All images are public and pinned to an explicit version tag (never `latest`). These are the Lab 1 releases; the images the stack runs today are listed in [Lab 5 — Sharding and replication](#lab-5--sharding-and-replication), under **Docker Hub images**.

| Service | Owner | Image | Port | Database | Lab 1 contract notes | Private repository |
| --- | --- | --- | --- | --- | --- | --- |
| Battle | Sava | [`ekkusuu/tamagotchi-battle-service:0.1.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-battle-service) | 8081 | `battle_db` | [lab-1-contract.md](docs/lab-1-contract.md) | [Ekkusuu/battle-service](https://github.com/Ekkusuu/battle-service) |
| Tamagotchi | Sava | [`ekkusuu/tamagotchi-tamagotchi-service:0.1.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-tamagotchi-service) | 8082 | `tamagotchi_db` | [lab-1-contract.md](docs/lab-1-contract.md) | [Ekkusuu/tamagotchi-service](https://github.com/Ekkusuu/tamagotchi-service) |
| Guild | Vica | [`nikvnln/tamagotchi-guild-service:0.1.1`](https://hub.docker.com/r/nikvnln/tamagotchi-guild-service) | 8083 | `guild_db` | [lab-1-contract-vica.md](docs/lab-1-contract-vica.md) | [vikanicologlo/guild-service](https://github.com/vikanicologlo/guild-service) |
| Notification | Vica | [`nikvnln/tamagotchi-notification-service:0.1.1`](https://hub.docker.com/r/nikvnln/tamagotchi-notification-service) | 8084 | `notification_db` | [lab-1-contract-vica.md](docs/lab-1-contract-vica.md) | [vikanicologlo/notification-service](https://github.com/vikanicologlo/notification-service) |
| User Management | Mădălina | [`madalina060504/tamagotchi-user-management-service:0.1.1`](https://hub.docker.com/r/madalina060504/tamagotchi-user-management-service) | 8085 | `user_management_db` | [lab-1-contract-madalina.md](docs/lab-1-contract-madalina.md) | [MadalinaDev/user-management-service](https://github.com/MadalinaDev/user-management-service) |
| Map | Mădălina | [`madalina060504/tamagotchi-map-service:0.1.1`](https://hub.docker.com/r/madalina060504/tamagotchi-map-service) | 8086 | `map_db` (PostGIS) | [lab-1-contract-madalina.md](docs/lab-1-contract-madalina.md) | [MadalinaDev/map-service](https://github.com/MadalinaDev/map-service) |
| Monster Raid | Sabina | [`sabinapopescu/tamagotchi-monster-raid-service:0.1.2`](https://hub.docker.com/r/sabinapopescu/tamagotchi-monster-raid-service) | 8087 | `raid_db` | [lab-1-contract-sabina.md](docs/lab-1-contract-sabina.md) | [sabinapopescu/monster-raid-service](https://github.com/sabinapopescu/monster-raid-service) |
| Package Registry | Sabina | [`sabinapopescu/tamagotchi-package-registry-service:0.1.0`](https://hub.docker.com/r/sabinapopescu/tamagotchi-package-registry-service) | 8088 | `registry_db` | [lab-1-contract-sabina.md](docs/lab-1-contract-sabina.md) | [sabinapopescu/package-registry-service](https://github.com/sabinapopescu/package-registry-service) |

The database is the public image [`postgis/postgis:16-3.4`](https://hub.docker.com/r/postgis/postgis): one container serves all eight databases, and PostGIS is needed only by Map.

### Requirements

- **Docker:** Docker Desktop (macOS, or Windows with WSL 2) or Docker Engine with the Compose v2 plugin (`docker compose version`). Nothing else is needed: no Go, Node.js or database install, and no access to the private repositories.
- **Free ports:** 5432 (Postgres, configurable with `POSTGRES_HOST_PORT` in `.env`) and 8081–8088.
- **Resources:** about 2 GB of memory and about 4 GB of disk space for Docker. The four NestJS images and `postgis/postgis` are about 0.5–0.85 GB each. Internet access is needed for the first `docker compose up`.
- **Apple Silicon:** Vica's images (Guild, Notification) and the database image `tamagotchi-postgres-ha` (from `0.6.1`) are multi-arch and run natively. The other ten custom images are published for amd64 only. Compose pins them to `platform: linux/amd64`, and Docker Desktop runs them through emulation (Rosetta). This is slower to start but needs no action.
- **Passwords:** `.env` holds nine passwords (Postgres superuser plus one per service). Use letters, digits and underscores only, because they are put into SQL and connection URLs unencoded. `.env` is git-ignored; only `.env.example` with placeholders is committed.

### Run

```sh
git clone https://github.com/MadalinaDev/tamagotchi-go-team-12.git
cd tamagotchi-go-team-12
cp .env.example .env          # replace every change_me
docker compose up -d --wait   # pulls the images, creates the databases, starts all services
docker compose ps             # every service with a healthcheck shows (healthy)
```

- **Startup order:** `postgres` starts first. On an empty `pgdata` volume, [`db/init/01-create-databases.sh`](db/init/01-create-databases.sh) creates the eight databases and their owners, and enables PostGIS in `map_db`. Services wait for Postgres to be healthy.
- **Services:** each service applies its own migrations. With `SEED_ON_START=true`, a service seeds itself only while its tables are empty. Reference copies of every seed are in [`db/seed/`](db/seed), and [`db/seed.md`](db/seed.md) explains the mechanism.
- **Data** is kept in the `pgdata` volume across `docker compose down` / `up`. `docker compose down -v` wipes it, and the next start re-creates and re-seeds everything.
- **Mocks:** all services run with `AUTH_MODE=mock` and `USE_MOCKS=true`. Callers are selected with `X-Mock-User-Id`, internal routes need `X-Service-Name`, and cross-service calls go to mock clients that use the contract types and the shared test IDs.

### Verify

Every service has a Postman collection in [`postman/`](postman/), and [`postman/local.postman_environment.json`](postman/local.postman_environment.json) has the base URLs and shared test IDs. Import a collection with the environment, set its token variables (last column below) to the values from `.env`, and run it top to bottom in the Collection Runner. Or use Newman from the repository root; without the tokens, the internal requests answer `401`:

```sh
set -a; . ./.env; set +a                       # loads the tokens the collections need
npx newman run postman/battle-service.postman_collection.json -e postman/local.postman_environment.json
npx newman run postman/tamagotchi-service.postman_collection.json -e postman/local.postman_environment.json
npx newman run postman/guild-service.postman_collection.json -e postman/local.postman_environment.json \
  --env-var service_token=$GUILD_SERVICE_TOKEN
npx newman run postman/notification-service.postman_collection.json -e postman/local.postman_environment.json \
  --env-var service_token=$NOTIFICATION_SERVICE_TOKEN
npx newman run postman/user-management-service.postman_collection.json -e postman/local.postman_environment.json \
  --env-var map_service_token=$MAP_SERVICE_TOKEN --env-var battle_service_token=$BATTLE_SERVICE_TOKEN
npx newman run postman/map-service.postman_collection.json -e postman/local.postman_environment.json
npx newman run postman/package-registry-service.postman_collection.json -e postman/local.postman_environment.json \
  --env-var service_token=$REGISTRY_SERVICE_TOKEN
npx newman run postman/monster-raid-service.postman_collection.json -e postman/local.postman_environment.json \
  --env-var service_token=$RAID_SERVICE_TOKEN
```

| Collection | Requests | Token variables, from `.env` |
| --- | --- | --- |
| battle-service | 14 | — |
| tamagotchi-service | 14 | — |
| guild-service | 42 | `service_token`: `GUILD_SERVICE_TOKEN` |
| notification-service | 15 | `service_token`: `NOTIFICATION_SERVICE_TOKEN` |
| user-management-service | 30 | `map_service_token`: `MAP_SERVICE_TOKEN`, `battle_service_token`: `BATTLE_SERVICE_TOKEN` |
| map-service | 12 | — |
| package-registry-service | 33 | `service_token`: `REGISTRY_SERVICE_TOKEN` |
| monster-raid-service | 31 | `service_token`: `RAID_SERVICE_TOKEN` |

Newman can report more requests than this: some collections also log in or poll from their scripts.

Every request asserts its status, and many also check the body. The collections can be re-run on the same data. The [Lab 1 smoke workflow](.github/workflows/lab1-smoke.yml) starts the same stack in GitHub Actions and runs all eight collections with Newman.

### Contract updates for Lab 1

The Lab 0 contract above remains the target design. What Lab 1 implements, pins down or leaves out is recorded per owner, and those pages are the contract changes to review:

- [Sava — Battle, Tamagotchi](docs/lab-1-contract.md)
- [Vica — Guild, Notification](docs/lab-1-contract-vica.md)
- [Mădălina — User Management, Map](docs/lab-1-contract-madalina.md)
- [Sabina — Monster Raid, Package Registry](docs/lab-1-contract-sabina.md)

The shared decisions are in the [Lab 1 conventions](docs/lab-1-conventions.md): ports, image names, environment variables, seed IDs and mocking rules. The main additions to the Lab 0 contract are:

- `GET /health` on every service;
- User Management's `POST /internal/v1/users/batch`;
- Guild's REST chat route `POST /api/v1/guilds/{guild_id}/messages`;
- the temporary `/internal/v1/dev/...` event routes.

**Known deviations from the Lab 0 contract** (conventions §14; the owner sections below list the service-specific details):

| Deviation | Services | Removed when |
| --- | --- | --- |
| `X-Mock-User-Id` / `X-Mock-Roles` instead of JWT validation via JWKS | all | Integration lab |
| `X-Service-Name` instead of scoped service credentials on `/internal/v1` | all | Integration lab |
| Other services replaced by `Mock<Name>Client` implementations with the contract types (`USE_MOCKS=true`) | all | Integration lab |
| No RabbitMQ; events go through an `EventPublisher` that logs them (User Management and Map through an outbox) | all producers | Later lab |
| Temporary `POST /internal/v1/dev/events` (Notification) and `POST /internal/v1/dev/raid-events` (Monster Raid) instead of queue consumers | Notification, Monster Raid | When RabbitMQ is added |
| `Idempotency-Key` accepted but not enforced; business operation IDs still are | all except User Management and Map, which enforce it | Later lab |
| WebSocket chat replaced by REST send and history; no leadership transfer | Guild | Later lab |
| Combat engine, reservations and settlements not exposed yet (CRUD subset) | Battle, Tamagotchi | Later lab |
| No timer workers or schedulers (lazy raid expiry, manual schedule activation), no attack rate limit, no staff/moderator endpoints | Monster Raid, Package Registry | Later lab |
| Push sent synchronously through a logging Firebase mock; no delivery jobs or retries | Notification | Later lab |

### Lab 1 grade mapping

| Grade | Requirement | Where |
| --- | --- | --- |
| 2 | Two CRUD services per person, pushed to GitHub | Private repositories in the image table, linked as submodules under [`services/`](services/) |
| 3 | Run instructions in the private READMEs | Each private README (run script, Docker, environment, tests) |
| 4 | Postman collection per service in the CPR | [`postman/`](postman/) (8 collections plus the shared environment) |
| 5 | Dockerised services in public Docker Hub repositories with version tags | Image table above |
| 6 | Database in Docker with volumes; credentials not committed | `postgres` + `pgdata` volume in [docker-compose.yml](docker-compose.yml); [`.env.example`](.env.example) only |
| 7 | Populate-if-empty seeds and one Compose file with images only, plus DB scripts in the CPR | [docker-compose.yml](docker-compose.yml) (no `build:`), [`db/init/`](db/init), [`db/seed/`](db/seed), [`db/seed.md`](db/seed.md) |
| 8 | Unit tests with ≥80% coverage | Private READMEs state the command and the coverage number |
| 9 | Mocks for the services each one depends on, with the contract types | `Mock<Name>Client` per dependency (conventions §7); listed in each contract note |
| 10 | Contract updated where needed; Docker Hub links and run requirements in the CPR README | This section and the four contract notes |

## Lab 1 — Running Sava's services

Sava's Go services implement the independent **Lab 1 CRUD subset** following the [team Lab 1 conventions](docs/lab-1-conventions.md), with the implemented surface recorded in the [Lab 1 contract addendum](docs/lab-1-contract.md). The Lab 0 combat, JWT, reservations, settlement and messaging sections above remain a target design. `X-Mock-User-Id` selects a simulated caller and does not verify identity; internal routes require `X-Service-Name`. Real integration is not implemented.

**Public Docker Hub images (public, versioned):**

- [`ekkusuu/tamagotchi-battle-service:0.1.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-battle-service) — REST on port 8081
- [`ekkusuu/tamagotchi-tamagotchi-service:0.1.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-tamagotchi-service) — REST on port 8082

**Requirements:** Docker Desktop (or Docker Engine + Compose v2), ports 8081–8082 free. Go is not required for the Compose path. Copy `.env.example` to `.env` and replace the placeholders with random passwords using letters, digits and underscores only (they are interpolated into SQL by `db/init`). Missing passwords stop Compose instead of silently using committed defaults. Service ports bind to localhost for this mock demo.

**Run everything (images only, no `build:` directives):**

```sh
cp .env.example .env   # set all nine *_PASSWORD values
docker compose up -d --wait
```

A single `postgres` container (PostGIS image) hosts all eight databases with one `pgdata` volume; `db/init/01-create-databases.sh` creates databases, owners and the Map PostGIS extension on first start. Data survives `docker compose down` / `up`; use `down -v` only to wipe everything. Each service applies its versioned migrations (`RUN_MIGRATIONS=true`) and seeds itself (`SEED_ON_START=true`) only when its tables are empty — Alice/Bob starters and one battle from the fixed convention IDs. Reference copies live in [`db/seed/`](db/seed); the mechanism is documented for Madalina's `db/seed.md`.

**Verify:** Postman collections in [`postman/`](postman/) assert every response, including CRUD, pagination, stale versions, duplicate starters after deletion, internal Tamagotchi endpoints, invalid IDs, structured errors and mock authorization. Import `postman/local.postman_environment.json` (fixed seed IDs, per-service base URLs) and run top to bottom. GitHub Actions runs both collections with Newman against published images on every Compose-related PR.

**Tests:** each private repo runs `go test ./...` (unit tests with in-memory stores, mock clients and sqlmock adapter tests, no external services needed). Real PostgreSQL integration tests run only against a disposable database whose name ends in `_test`. Per the updated rubric the 80% coverage gate and the run/test helper scripts were removed; see [audit evidence and remaining team work](docs/lab-1-audit.md).

**Team deployment:** the common Compose file now runs all eight services; see [Lab 1 — Running the whole system](#lab-1--running-the-whole-system).

## Lab 1 — Running User Management and Map

Mădălina's NestJS + Prisma services follow the [team Lab 1 conventions](docs/lab-1-conventions.md). They implement the full Lab 0 contract for their endpoints, including wallet settlement rules and PostGIS proximity with one `UsersNearby` event per encounter. The [Lab 1 contract notes](docs/lab-1-contract-madalina.md) list what Lab 1 adds to or pins down in the contract: the new `POST /internal/v1/users/batch`, token claims, error codes and the Map decisions. `AUTH_MODE=mock` selects the caller with `X-Mock-User-Id` (and `X-Service-Name` on internal routes). User Management also issues real RS256 tokens (login, refresh, logout, JWKS), which it accepts next to the mock header.

**Public Docker Hub images (public, versioned):**

- [`madalina060504/tamagotchi-user-management-service:0.1.1`](https://hub.docker.com/r/madalina060504/tamagotchi-user-management-service) — REST on port 8085
- [`madalina060504/tamagotchi-map-service:0.1.1`](https://hub.docker.com/r/madalina060504/tamagotchi-map-service) — REST on port 8086

`0.1.1` is the first release that follows the conventions (`DB_*`, `AUTH_MODE`, `USE_MOCKS`, `SEED_ON_START`). The earlier `0.1.0` images under other names predate them and are not used here.

**Requirements:** Docker Desktop (on Windows with WSL 2) or Docker Engine + Compose v2, and ports 5432 and 8085–8086 free. Node.js is not needed for the Compose path. Both services run inside the shared stack started by `docker compose up -d --wait` above; `db/init` creates `user_management_db` and `map_db` (with PostGIS).

**Data:** each container applies its Prisma migrations on start. User Management seeds Alice, Bob, Carol and admin (password `password123`), the Alice–Bob friendship, Carol's enemy marker on Bob and wallet balances, but only while its users table is empty. Map has nothing to seed because locations are live data. See [`db/seed.md`](db/seed.md).

**Mocks (`USE_MOCKS=true`):** User Management replaces Package Registry (registrations and raid definitions consistent with the seed). Map replaces User Management (relationships and profiles consistent with the seed). Events go to a transactional outbox and are logged instead of published to RabbitMQ.

**Verify:** import `postman/local.postman_environment.json` and run `postman/user-management-service.postman_collection.json` (30 requests) and `postman/map-service.postman_collection.json` (12 requests) top to bottom. Every request asserts its status and body, and both collections can run repeatedly against the same data. The Lab 1 smoke workflow runs them with Newman as well.

**Differences from the conventions:** PostgreSQL-only storage (no `STORAGE=memory`), and `Idempotency-Key` is enforced on mutating routes as the contract requires. Both are listed in [section 14 of the conventions](docs/lab-1-conventions.md#14-known-deviations-from-the-lab-0-contract-in-lab-1). Private READMEs document the endpoints, configuration and error codes.

## Lab 1 — Running Sabina's services

Sabina's NestJS + Prisma services implement the **Lab 1 subset** of the [team Lab 1 conventions](docs/lab-1-conventions.md) (§13). The [Lab 1 contract notes](docs/lab-1-contract-sabina.md) list what differs from the Lab 0 contract above. `X-Mock-User-Id` selects a simulated caller (`X-Mock-Roles: admin` for a global admin); internal routes require `X-Service-Name`. Other services are mocked.

**Public Docker Hub images (versioned):**

- [`sabinapopescu/tamagotchi-monster-raid-service:0.1.2`](https://hub.docker.com/r/sabinapopescu/tamagotchi-monster-raid-service): REST on port 8087, database `raid_db` / `raid_user`
- [`sabinapopescu/tamagotchi-package-registry-service:0.1.0`](https://hub.docker.com/r/sabinapopescu/tamagotchi-package-registry-service): REST on port 8088, database `registry_db` / `registry_user`

**Requirements:** Docker Desktop (or Docker Engine + Compose v2), ports 8087–8088 free. Node.js is not required to run the images. Database passwords must use letters, digits and underscores only, as for the rest of the stack: the entrypoint puts them into `DATABASE_URL` without encoding.

**Environment:** `PORT`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `RUN_MIGRATIONS=true` and `AUTH_MODE=mock`. The entrypoint builds `DATABASE_URL`, runs `prisma migrate deploy`, then starts the service as a non-root user. Neither service seeds data; the Postman collections create what they need.

**Run with the team stack:** both services are in [docker-compose.yml](docker-compose.yml) (`monster-raid-service`, `package-registry-service`) on the shared `postgres` with `RAID_DB_PASSWORD` / `REGISTRY_DB_PASSWORD` from `.env`:

```sh
cp .env.example .env   # set all nine *_PASSWORD values
docker compose up -d --wait
```

**Run standalone** (only these two services, each with its own Postgres):

```sh
docker network create tamagotchi-lab1
docker run -d --name registry-db --network tamagotchi-lab1 -e POSTGRES_DB=registry_db \
  -e POSTGRES_USER=registry_user -e POSTGRES_PASSWORD=<registry password> \
  -v registry-pgdata:/var/lib/postgresql/data postgres:16
docker run -d --name raid-db --network tamagotchi-lab1 -e POSTGRES_DB=raid_db \
  -e POSTGRES_USER=raid_user -e POSTGRES_PASSWORD=<raid password> \
  -v raid-pgdata:/var/lib/postgresql/data postgres:16

docker run -d --name package-registry-service --network tamagotchi-lab1 -p 8088:8088 \
  --restart on-failure -e PORT=8088 -e DB_HOST=registry-db -e DB_PORT=5432 \
  -e DB_NAME=registry_db -e DB_USER=registry_user -e DB_PASSWORD=<registry password> \
  -e RUN_MIGRATIONS=true -e AUTH_MODE=mock \
  sabinapopescu/tamagotchi-package-registry-service:0.1.0
docker run -d --name monster-raid-service --network tamagotchi-lab1 -p 8087:8087 \
  --restart on-failure -e PORT=8087 -e DB_HOST=raid-db -e DB_PORT=5432 \
  -e DB_NAME=raid_db -e DB_USER=raid_user -e DB_PASSWORD=<raid password> \
  -e RUN_MIGRATIONS=true -e AUTH_MODE=mock \
  sabinapopescu/tamagotchi-monster-raid-service:0.1.2
```

`--restart on-failure` retries while Postgres is still starting. Each service repository also ships a `docker-compose.yml` for running it with its own database.

**Verify:** import [`postman/package-registry-service.postman_collection.json`](postman/package-registry-service.postman_collection.json) and [`postman/monster-raid-service.postman_collection.json`](postman/monster-raid-service.postman_collection.json) with `postman/local.postman_environment.json` (`registry_base_url`, `raid_base_url`) and run each top to bottom. Every endpoint has a request with an example body and status/shape assertions. The collections can be re-run on the same database. GitHub Actions (Lab 1 smoke) runs both with Newman against the published images, after the Map collection. Monster Raid has no RabbitMQ in Lab 1, so its first request creates a raid through the temporary `POST /internal/v1/dev/raid-events`.

**Lab 1 deviations (Sabina's services):**

| Deviation | Service | Removed when |
| --- | --- | --- |
| `X-Mock-User-Id` / `X-Mock-Roles` instead of JWT validation via JWKS | both | Integration lab |
| `X-Service-Name` instead of scoped service credentials on `/internal/v1` | both | Integration lab |
| `Idempotency-Key` accepted but not enforced (business operation ids still are) | both | Later lab |
| No RabbitMQ or outbox; events are logged through `EventPublisher` | both | Later lab |
| Other services replaced by mock clients with the contract types and shared test IDs | both | Integration lab |
| Temporary `POST /internal/v1/dev/raid-events` instead of consuming `raid.scheduling.v1` | Monster Raid | When RabbitMQ is added |
| No timer worker: an overdue raid fails lazily on the next request that loads it | Monster Raid | Later lab |
| No `429` attack rate limit; no cancellation tombstones (`RaidCancellationRequested` not consumed); settlement retries only on the next request | Monster Raid | Later labs |
| Staff/moderator endpoints skipped; the package developer is the only package staff | Package Registry | Later lab |
| No persisted scheduler; schedules are activated only through `POST …/activate` | Package Registry | Later lab |

## Lab 1 — Running Vica's services

Vica's Go services implement the **Lab 1 subset** of the [team Lab 1 conventions](docs/lab-1-conventions.md) (§13). The [Lab 1 contract notes](docs/lab-1-contract-vica.md) list what differs from the Lab 0 contract above. `X-Mock-User-Id` selects a simulated caller; internal routes require `X-Service-Name`. With `USE_MOCKS=true`, User Management, Package Registry, Guild (for Notification) and Firebase are mocked; with `false`, real HTTP clients call the other services (Firebase stays a logging mock).

**Public Docker Hub images (public, versioned, linux/amd64 and linux/arm64):**

- [`nikvnln/tamagotchi-guild-service:0.1.1`](https://hub.docker.com/r/nikvnln/tamagotchi-guild-service): REST on port 8083, database `guild_db` / `guild_user`
- [`nikvnln/tamagotchi-notification-service:0.1.1`](https://hub.docker.com/r/nikvnln/tamagotchi-notification-service): REST on port 8084, database `notification_db` / `notification_user`

**Requirements:** Docker Desktop (or Docker Engine + Compose v2), ports 8083–8084 free (and 5432 for Postgres, or set `POSTGRES_HOST_PORT` in `.env`). Go is not required to run the images; Go 1.22+ only for `go run` from the private repositories. Database passwords: letters, digits and underscores.

**Environment:** `PORT`, `STORAGE` (`memory` or `postgres`), `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_SSLMODE`, `RUN_MIGRATIONS`, `USE_MOCKS`, `AUTH_MODE=mock`, `SEED_ON_START`, plus `USER_MANAGEMENT_URL` / `REGISTRY_URL` (Guild) and `GUILD_URL` (Notification) for the real clients. With Postgres, each service applies its SQL migrations (golang-migrate, embedded in the binary) on start. `GET /health` reports readiness, and the images have a `HEALTHCHECK`.

**Data:** with `SEED_ON_START=true`, and only while their tables are empty, Guild creates guild Founders `…00c1` (leader Alice, members Bob and Carol), and Notification puts Alice's friend request and battle challenge in Bob's inbox. Reference copies are [`db/seed/guild-service.sql`](db/seed/guild-service.sql) and [`db/seed/notification-service.sql`](db/seed/notification-service.sql).

**Run with the team stack:** both services are in [docker-compose.yml](docker-compose.yml) (`guild-service`, `notification-service`) on the shared `postgres`, with `GUILD_DB_PASSWORD` / `NOTIFICATION_DB_PASSWORD` from `.env`:

```sh
cp .env.example .env   # set all nine *_PASSWORD values
docker compose up -d --wait
# or only these two: docker compose up -d --wait postgres guild-service notification-service
```

**Run standalone** (one service with its own Postgres):

```sh
docker network create tamagotchi-lab1
docker run -d --name guild-db --network tamagotchi-lab1 -e POSTGRES_DB=guild_db \
  -e POSTGRES_USER=guild_user -e POSTGRES_PASSWORD=<guild password> \
  -v guild-pgdata:/var/lib/postgresql/data postgres:16
docker run -d --name guild-service --network tamagotchi-lab1 -p 8083:8083 \
  --restart on-failure -e PORT=8083 -e DB_HOST=guild-db -e DB_PORT=5432 \
  -e DB_NAME=guild_db -e DB_USER=guild_user -e DB_PASSWORD=<guild password> \
  -e STORAGE=postgres -e RUN_MIGRATIONS=true -e USE_MOCKS=true -e SEED_ON_START=true -e AUTH_MODE=mock \
  nikvnln/tamagotchi-guild-service:0.1.1
```

Notification works the same way with `notification_db` / `notification_user`, port 8084 and `nikvnln/tamagotchi-notification-service:0.1.1`. Without any database: `docker run --rm -p 8083:8083 nikvnln/tamagotchi-guild-service:0.1.1` (`STORAGE=memory`). The private repositories have `run.sh` (`./run.sh`, `./run.sh test`, `./run.sh docker`) for running from source.

**Tests:** `./run.sh test` in each private repository runs the unit tests with the race detector. The same repository suite runs against memory and, given a disposable `*_test` database, Postgres. Coverage of `internal/` is 97.0% (Guild) and 97.2% (Notification) with the Postgres suite; details are in the private READMEs.

**Verify:** run [`postman/guild-service.postman_collection.json`](postman/guild-service.postman_collection.json) (31 requests) and [`postman/notification-service.postman_collection.json`](postman/notification-service.postman_collection.json) (12 requests) top to bottom, against the seeded data. Each collection carries its own `base_url`, `user_id` and `admin_id` variables, so they work with or without `postman/local.postman_environment.json`. Every request asserts its status. Both collections can be re-run on the same database: the Guild flow leaves Founders as seeded. Notification has no RabbitMQ in Lab 1, so its events arrive through the temporary `POST /internal/v1/dev/events`.

**Lab 1 deviations (Vica's services):**

| Deviation | Service | Removed when |
| --- | --- | --- |
| `X-Mock-User-Id` instead of JWT validation via JWKS | both | Integration lab |
| `X-Service-Name` instead of scoped service credentials on `/internal/v1` | both | Integration lab |
| `Idempotency-Key` accepted but not enforced (business keys still are) | both | Later lab |
| Other services replaced by mock clients with the contract types and shared test IDs | both | Integration lab |
| WebSocket chat and chat tickets replaced by REST `POST`/`GET /api/v1/guilds/{guild_id}/messages` | Guild | Later lab |
| Leadership transfer not exposed; the leader can only disband | Guild | Later lab |
| No RabbitMQ or outbox; `GuildInvited` is logged through `EventPublisher` | Guild | Later lab |
| Temporary `POST /internal/v1/dev/events` instead of consuming `notification.events.v1` | Notification | When RabbitMQ is added |
| Push sent synchronously through a logging Firebase mock; no delivery jobs, retries or invalid-token cleanup | Notification | Later lab |

## Repository setup and Lab 0 checklist

The common repository stores shared documentation, collaboration files and Git submodule pointers. Each private service repository stores that service's README and, in later labs, implementation.

| Service path | Repository | Setup state |
| --- | --- | --- |
| `services/battle-service` | [Ekkusuu/battle-service](https://github.com/Ekkusuu/battle-service) | Lab 1 CRUD implementation published; linked as submodule |
| `services/tamagotchi-service` | [Ekkusuu/tamagotchi-service](https://github.com/Ekkusuu/tamagotchi-service) | Lab 1 CRUD implementation published; linked as submodule |
| `services/guild-service` | [vikanicologlo/guild-service](https://github.com/vikanicologlo/guild-service) | Lab 2 implementation (`v0.3.0`, image `0.3.0`): gateway integration, WebSocket chat, task controls, CI; linked as submodule |
| `services/notification-service` | [vikanicologlo/notification-service](https://github.com/vikanicologlo/notification-service) | Lab 2 implementation (`v0.3.0`, image `0.3.0`): gateway integration, task controls, CI; linked as submodule |
| `services/user-management-service` | [MadalinaDev/user-management-service](https://github.com/MadalinaDev/user-management-service) | Lab 1 implementation published (`v0.1.1`); linked as submodule |
| `services/map-service` | [MadalinaDev/map-service](https://github.com/MadalinaDev/map-service) | Lab 1 implementation published (`v0.1.1`); linked as submodule |
| `services/monster-raid-service` | [sabinapopescu/monster-raid-service](https://github.com/sabinapopescu/monster-raid-service) | Lab 1 implementation published (image `0.1.2`); linked as submodule |
| `services/package-registry-service` | [sabinapopescu/package-registry-service](https://github.com/sabinapopescu/package-registry-service) | Lab 1 implementation published (image `0.1.0`); linked as submodule |
| `services/gateway-service` | [MadalinaDev/gateway-service](https://github.com/MadalinaDev/gateway-service) | Lab 2: repository set up (README, PR template, PR policy, `main`/`dev`); professor and all teammates invited; linked as submodule |
| `services/service-discovery` | [MadalinaDev/service-discovery](https://github.com/MadalinaDev/service-discovery) | Lab 3: README, PR policy and CI (tests on PRs, image on merge to `main`); professor and all teammates invited; linked as submodule |
| `services/message-broker` | [MadalinaDev/message-broker](https://github.com/MadalinaDev/message-broker) | Lab 4: README, PR policy and CI (generated gRPC code, lint and tests on PRs, image on merge to `main`); all teammates invited; linked as submodule |
| `services/etl-service` | [MadalinaDev/etl-service](https://github.com/MadalinaDev/etl-service) | Lab 5: README, PR policy and CI (lint, unit and Postgres integration tests on PRs, image on merge to `main`); professors and all teammates invited; linked as submodule |

Do not add fake submodules or copy private source into public folders. A real submodule needs a remote URL and an existing commit. To add one from the common repo after the service owner has pushed its README:

```sh
git switch dev
git pull --ff-only
git switch -c chore/lab-0/link-my-services
git submodule add https://github.com/OWNER/SERVICE.git services/SERVICE
git add .gitmodules services/SERVICE
git commit -m "chore(submodules): link my service repository"
git push -u origin chore/lab-0/link-my-services
# Open a PR into dev.
```

Clone the public repo normally to read the design. Initialize only the private submodules you can access: `git submodule update --init services/battle-service`. A full recursive clone needs access to all eight private repositories; teammates are intentionally not granted that access. Submodules pin commits, not the latest remote branch; submit a new pointer update after service changes.

### Project board

**Owner action: Mădălina will create/link the Project.** The current contributor token lacks Project permissions, and the team chose owner setup. See [the task backlog](docs/backlog.md) and [remaining setup actions](docs/lab-0-checklist.md). Add the Project URL here after linking it. A Markdown checklist alone does **not** meet the grade-9 GitHub Project requirement.

[Twelve repository issues](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues) are ready to add to the board: seven remaining Lab 0 coordination/setup tasks and five future implementation planning tasks. Project creation is tracked in [#3](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/3); branch protection in [#2](https://github.com/MadalinaDev/tamagotchi-go-team-12/issues/2).

### Grade mapping

| Grade | Requirement | Evidence / remaining action |
| --- | --- | --- |
| 2 | Four-person team + Team Definition Excel | Team listed above; team must confirm Excel |
| 3 | One common public repository | This repository |
| 4 | Service boundaries + architecture diagram | This README |
| 5 | Two languages, technologies, communication and rationale | This README |
| 6 | Data management and complete request/response contracts | This README; review proposed rules with all owners |
| 7 | Configure/document GitHub contribution workflow | Policy and PR files included; verify owner-only protection settings |
| 8 | Private service repos, professor access, real submodules | Repository table; invitations and pending submodules need completion |
| 9 | Linked GitHub Project | Pending creation/link verification |
| 10 | Relevant contracts in every private README | Owners copy agreed service schemas, APIs, events, dependency contracts and common conventions |

The lab allocates **one week**. Register the presentation slot in the professor's Teams Excel before it closes at **08:00 on presentation day**; the PDF does not provide the sheet link or an exact team-specific presentation date. Professor invitations and Excel entries are team actions, not inferred as completed by repository setup.
