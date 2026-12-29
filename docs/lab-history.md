# Lab history

What each lab delivered, moved here from the README unchanged except for relative links. These sections describe **earlier releases**: their ports, image tags, run steps and design choices may no longer hold. [README.md](../README.md) describes the current system. Words such as "above" or "this section" refer to the README as it was then.

## Contents

- [Lab 0 — original design text](#lab-0--original-design-text)
- [Repository setup and Lab 0 checklist](#repository-setup-and-lab-0-checklist)
- [Lab 1 — Running the whole system](#lab-1--running-the-whole-system)
- [Lab 1 — Running Sava's services](#lab-1--running-savas-services)
- [Lab 1 — Running User Management and Map](#lab-1--running-user-management-and-map)
- [Lab 1 — Running Sabina's services](#lab-1--running-sabinas-services)
- [Lab 1 — Running Vica's services](#lab-1--running-vicas-services)
- [Lab 2 — Running through the Gateway](#lab-2--running-through-the-gateway)
- [Lab 2 — Vica's services behind the Gateway](#lab-2--vicas-services-behind-the-gateway)
- [Lab 2 — User Management and Map behind the Gateway](#lab-2--user-management-and-map-behind-the-gateway)
- [Lab 3 — Scaling up](#lab-3--scaling-up)
- [Lab 3 — Service Discovery, Gateway, User Management and Map](#lab-3--service-discovery-gateway-user-management-and-map)
- [Lab 3 — Sabina's services with replicas](#lab-3--sabinas-services-with-replicas)
- [Lab 3 — Sava's services with replicas](#lab-3--savas-services-with-replicas)
- [Lab 3 — Vica's services with replicas](#lab-3--vicas-services-with-replicas)
- [Lab 4 — Message broker](#lab-4--message-broker)
- [Lab 5 — Sharding and replication](#lab-5--sharding-and-replication)

## Lab 0 — original design text

The README's opening paragraphs, and the passages the current README replaced with updated ones.

Lab 0 plans a microservice backend where independently developed pet-care apps share users, creatures, battles, guilds and raids. Each app (a **package**) can define its own care statistics; global services provide interoperability without forcing all packages to use the same hunger/happiness model.

**Status:** architecture and communication-contract proposal for implementation in later labs. The service allocation and technology split below are confirmed; the concrete gameplay constants and API design are the initial baseline for team review. **Lab 1:** all eight services are implemented, published on Docker Hub and started together by [docker-compose.yml](../docker-compose.yml). See [Lab 1 — Running the whole system](#lab-1--running-the-whole-system) for the images, requirements, run steps and contract updates. **Lab 4:** a message broker now sits between the gateway and the services and between the services themselves; see [Lab 4 — Message broker](#lab-4--message-broker) and the [architecture](../README.md#architecture). **Lab 5:** the databases run on a replicated Patroni cluster with automatic failover, the gateway and the broker share a sharded cache (consistent hashing), an ETL service loads a data warehouse, and account deletion is a saga coordinated by the broker; see [Lab 5 — Sharding and replication](#lab-5--sharding-and-replication).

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

Since Lab 4 every service-to-service call goes through the message broker (HTTP on the same `/internal/...` paths, or gRPC `Broker.Call`), and events become topics as their owners adopt them ([Lab 4 conventions](lab-4-conventions.md), section 6.6).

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

## Contribution workflow

This section defines the team policy. **Documented rules are not proof that GitHub enforcement is enabled**; owner actions are tracked in [the setup checklist](lab-0-checklist.md).

- `main`: presentation-ready milestones. `dev`: integration. Both are permanent.
- Create task branches from updated `dev`: `<type>/<short-kebab-description>` with an optional `lab-<number>/` segment (for example `<type>/lab-0/<short-kebab-description>`), where type is `feat`, `fix`, `docs`, `test`, `refactor` or `chore`.
- Use Conventional Commits: `docs(battle): define combat contracts`, `chore(submodules): link tamagotchi service`. Write your own contributions from your own account; review shared contracts with the service owners.
- Task PRs target `dev`, use the [PR template](../.github/pull_request_template.md), pass **PR policy**, and receive **one teammate approval** on the latest changes. Resolve review discussions before merging. Any changed cross-service contract needs review by an affected owner.
- Squash task PRs into `dev`, then delete the task branch. Release PRs go **`dev` → `main` using a merge commit**, preserving the shared ancestry of the long-lived branches. Do not squash/rebase repeated releases between those branches.
- Protect `main` and `dev`: require PRs, one approval, dismiss stale approvals, resolve conversations and require the `PR policy` check. Block force pushes/deletion. Do not require linear history on `main`, because milestone merges use merge commits. Avoid administrator bypass.
- Bootstrap exception: an empty repository needs one initial setup commit to establish `main`/`dev`. Any subsequent unreviewed bootstrap merge must be explicitly recorded in the PR; it is not the normal contribution workflow.
- PR title: `<type>(<scope>): <imperative summary>`. Description: **Summary**, **Verification**, **Contract impact**, **Checklist**. Explain checks performed; do not claim tests ran when only docs changed.
- Lab 0 verification is documentation/contract review, link checks and PR-policy CI. There is no runnable-service coverage claim. During implementation, target **80% line coverage for business logic**, plus mandatory tests for wallet/pet settlement, authorization, concurrency and failure recovery even if coverage already passes. Each service configures its own test runner and measures coverage locally/CI.
- Tag milestones on `main`: `v0.1.0` for Lab 0, `v0.2.0` for the next pre-1.0 milestone; patch versions for compatible fixes. A public stable API reaches `v1.0.0`; breaking changes after that increase major. Tags represent completed milestones, not unreviewed drafts.
- Keep secrets, `.env`, Firebase service-account keys and dependencies out of Git. Use placeholders in `.env.example`. Individual repos must apply their own `.gitignore` because the parent repo's ignore file does not govern submodule contents.

Private repos admit the professor(s), not teammates, as required by the lab. Peer review of shared contracts happens in this public repo; the private owner applies the agreed contract in their own README. Do not require an unavailable teammate approval in private repo settings.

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

**Owner action: Mădălina will create/link the Project.** The current contributor token lacks Project permissions, and the team chose owner setup. See [the task backlog](backlog.md) and [remaining setup actions](lab-0-checklist.md). Add the Project URL here after linking it. A Markdown checklist alone does **not** meet the grade-9 GitHub Project requirement.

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

## Lab 1 — Running the whole system

All eight services are published on Docker Hub and started together by one Compose file. This section is the entry point for Lab 1. The owner sections below give per-service details.

### Docker Hub images

All images are public and pinned to an explicit version tag (never `latest`). These are the Lab 1 releases; the images the stack runs today are listed in [Lab 5 — Sharding and replication](#lab-5--sharding-and-replication), under **Docker Hub images**.

| Service | Owner | Image | Port | Database | Lab 1 contract notes | Private repository |
| --- | --- | --- | --- | --- | --- | --- |
| Battle | Sava | [`ekkusuu/tamagotchi-battle-service:0.1.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-battle-service) | 8081 | `battle_db` | [lab-1-contract.md](lab-1-contract.md) | [Ekkusuu/battle-service](https://github.com/Ekkusuu/battle-service) |
| Tamagotchi | Sava | [`ekkusuu/tamagotchi-tamagotchi-service:0.1.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-tamagotchi-service) | 8082 | `tamagotchi_db` | [lab-1-contract.md](lab-1-contract.md) | [Ekkusuu/tamagotchi-service](https://github.com/Ekkusuu/tamagotchi-service) |
| Guild | Vica | [`nikvnln/tamagotchi-guild-service:0.1.1`](https://hub.docker.com/r/nikvnln/tamagotchi-guild-service) | 8083 | `guild_db` | [lab-1-contract-vica.md](lab-1-contract-vica.md) | [vikanicologlo/guild-service](https://github.com/vikanicologlo/guild-service) |
| Notification | Vica | [`nikvnln/tamagotchi-notification-service:0.1.1`](https://hub.docker.com/r/nikvnln/tamagotchi-notification-service) | 8084 | `notification_db` | [lab-1-contract-vica.md](lab-1-contract-vica.md) | [vikanicologlo/notification-service](https://github.com/vikanicologlo/notification-service) |
| User Management | Mădălina | [`madalina060504/tamagotchi-user-management-service:0.1.1`](https://hub.docker.com/r/madalina060504/tamagotchi-user-management-service) | 8085 | `user_management_db` | [lab-1-contract-madalina.md](lab-1-contract-madalina.md) | [MadalinaDev/user-management-service](https://github.com/MadalinaDev/user-management-service) |
| Map | Mădălina | [`madalina060504/tamagotchi-map-service:0.1.1`](https://hub.docker.com/r/madalina060504/tamagotchi-map-service) | 8086 | `map_db` (PostGIS) | [lab-1-contract-madalina.md](lab-1-contract-madalina.md) | [MadalinaDev/map-service](https://github.com/MadalinaDev/map-service) |
| Monster Raid | Sabina | [`sabinapopescu/tamagotchi-monster-raid-service:0.1.2`](https://hub.docker.com/r/sabinapopescu/tamagotchi-monster-raid-service) | 8087 | `raid_db` | [lab-1-contract-sabina.md](lab-1-contract-sabina.md) | [sabinapopescu/monster-raid-service](https://github.com/sabinapopescu/monster-raid-service) |
| Package Registry | Sabina | [`sabinapopescu/tamagotchi-package-registry-service:0.1.0`](https://hub.docker.com/r/sabinapopescu/tamagotchi-package-registry-service) | 8088 | `registry_db` | [lab-1-contract-sabina.md](lab-1-contract-sabina.md) | [sabinapopescu/package-registry-service](https://github.com/sabinapopescu/package-registry-service) |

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

- **Startup order:** `postgres` starts first. On an empty `pgdata` volume, [`db/init/01-create-databases.sh`](../db/init/01-create-databases.sh) creates the eight databases and their owners, and enables PostGIS in `map_db`. Services wait for Postgres to be healthy.
- **Services:** each service applies its own migrations. With `SEED_ON_START=true`, a service seeds itself only while its tables are empty. Reference copies of every seed are in [`db/seed/`](../db/seed), and [`db/seed.md`](../db/seed.md) explains the mechanism.
- **Data** is kept in the `pgdata` volume across `docker compose down` / `up`. `docker compose down -v` wipes it, and the next start re-creates and re-seeds everything.
- **Mocks:** all services run with `AUTH_MODE=mock` and `USE_MOCKS=true`. Callers are selected with `X-Mock-User-Id`, internal routes need `X-Service-Name`, and cross-service calls go to mock clients that use the contract types and the shared test IDs.

### Verify

Every service has a Postman collection in [`postman/`](../postman/), and [`postman/local.postman_environment.json`](../postman/local.postman_environment.json) has the base URLs and shared test IDs. Import a collection with the environment, set its token variables (last column below) to the values from `.env`, and run it top to bottom in the Collection Runner. Or use Newman from the repository root; without the tokens, the internal requests answer `401`:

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

Every request asserts its status, and many also check the body. The collections can be re-run on the same data. The [Lab 1 smoke workflow](../.github/workflows/lab1-smoke.yml) starts the same stack in GitHub Actions and runs all eight collections with Newman.

### Contract updates for Lab 1

The Lab 0 contract above remains the target design. What Lab 1 implements, pins down or leaves out is recorded per owner, and those pages are the contract changes to review:

- [Sava — Battle, Tamagotchi](lab-1-contract.md)
- [Vica — Guild, Notification](lab-1-contract-vica.md)
- [Mădălina — User Management, Map](lab-1-contract-madalina.md)
- [Sabina — Monster Raid, Package Registry](lab-1-contract-sabina.md)

The shared decisions are in the [Lab 1 conventions](lab-1-conventions.md): ports, image names, environment variables, seed IDs and mocking rules. The main additions to the Lab 0 contract are:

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
| 2 | Two CRUD services per person, pushed to GitHub | Private repositories in the image table, linked as submodules under [`services/`](../services/) |
| 3 | Run instructions in the private READMEs | Each private README (run script, Docker, environment, tests) |
| 4 | Postman collection per service in the CPR | [`postman/`](../postman/) (8 collections plus the shared environment) |
| 5 | Dockerised services in public Docker Hub repositories with version tags | Image table above |
| 6 | Database in Docker with volumes; credentials not committed | `postgres` + `pgdata` volume in [docker-compose.yml](../docker-compose.yml); [`.env.example`](../.env.example) only |
| 7 | Populate-if-empty seeds and one Compose file with images only, plus DB scripts in the CPR | [docker-compose.yml](../docker-compose.yml) (no `build:`), [`db/init/`](../db/init), [`db/seed/`](../db/seed), [`db/seed.md`](../db/seed.md) |
| 8 | Unit tests with ≥80% coverage | Private READMEs state the command and the coverage number |
| 9 | Mocks for the services each one depends on, with the contract types | `Mock<Name>Client` per dependency (conventions §7); listed in each contract note |
| 10 | Contract updated where needed; Docker Hub links and run requirements in the CPR README | This section and the four contract notes |

## Lab 1 — Running Sava's services

Sava's Go services implement the independent **Lab 1 CRUD subset** following the [team Lab 1 conventions](lab-1-conventions.md), with the implemented surface recorded in the [Lab 1 contract addendum](lab-1-contract.md). The Lab 0 combat, JWT, reservations, settlement and messaging sections above remain a target design. `X-Mock-User-Id` selects a simulated caller and does not verify identity; internal routes require `X-Service-Name`. Real integration is not implemented.

**Public Docker Hub images (public, versioned):**

- [`ekkusuu/tamagotchi-battle-service:0.1.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-battle-service) — REST on port 8081
- [`ekkusuu/tamagotchi-tamagotchi-service:0.1.0`](https://hub.docker.com/r/ekkusuu/tamagotchi-tamagotchi-service) — REST on port 8082

**Requirements:** Docker Desktop (or Docker Engine + Compose v2), ports 8081–8082 free. Go is not required for the Compose path. Copy `.env.example` to `.env` and replace the placeholders with random passwords using letters, digits and underscores only (they are interpolated into SQL by `db/init`). Missing passwords stop Compose instead of silently using committed defaults. Service ports bind to localhost for this mock demo.

**Run everything (images only, no `build:` directives):**

```sh
cp .env.example .env   # set all nine *_PASSWORD values
docker compose up -d --wait
```

A single `postgres` container (PostGIS image) hosts all eight databases with one `pgdata` volume; `db/init/01-create-databases.sh` creates databases, owners and the Map PostGIS extension on first start. Data survives `docker compose down` / `up`; use `down -v` only to wipe everything. Each service applies its versioned migrations (`RUN_MIGRATIONS=true`) and seeds itself (`SEED_ON_START=true`) only when its tables are empty — Alice/Bob starters and one battle from the fixed convention IDs. Reference copies live in [`db/seed/`](../db/seed); the mechanism is documented for Madalina's `db/seed.md`.

**Verify:** Postman collections in [`postman/`](../postman/) assert every response, including CRUD, pagination, stale versions, duplicate starters after deletion, internal Tamagotchi endpoints, invalid IDs, structured errors and mock authorization. Import `postman/local.postman_environment.json` (fixed seed IDs, per-service base URLs) and run top to bottom. GitHub Actions runs both collections with Newman against published images on every Compose-related PR.

**Tests:** each private repo runs `go test ./...` (unit tests with in-memory stores, mock clients and sqlmock adapter tests, no external services needed). Real PostgreSQL integration tests run only against a disposable database whose name ends in `_test`. Per the updated rubric the 80% coverage gate and the run/test helper scripts were removed; see [audit evidence and remaining team work](lab-1-audit.md).

**Team deployment:** the common Compose file now runs all eight services; see [Lab 1 — Running the whole system](#lab-1--running-the-whole-system).

## Lab 1 — Running User Management and Map

Mădălina's NestJS + Prisma services follow the [team Lab 1 conventions](lab-1-conventions.md). They implement the full Lab 0 contract for their endpoints, including wallet settlement rules and PostGIS proximity with one `UsersNearby` event per encounter. The [Lab 1 contract notes](lab-1-contract-madalina.md) list what Lab 1 adds to or pins down in the contract: the new `POST /internal/v1/users/batch`, token claims, error codes and the Map decisions. `AUTH_MODE=mock` selects the caller with `X-Mock-User-Id` (and `X-Service-Name` on internal routes). User Management also issues real RS256 tokens (login, refresh, logout, JWKS), which it accepts next to the mock header.

**Public Docker Hub images (public, versioned):**

- [`madalina060504/tamagotchi-user-management-service:0.1.1`](https://hub.docker.com/r/madalina060504/tamagotchi-user-management-service) — REST on port 8085
- [`madalina060504/tamagotchi-map-service:0.1.1`](https://hub.docker.com/r/madalina060504/tamagotchi-map-service) — REST on port 8086

`0.1.1` is the first release that follows the conventions (`DB_*`, `AUTH_MODE`, `USE_MOCKS`, `SEED_ON_START`). The earlier `0.1.0` images under other names predate them and are not used here.

**Requirements:** Docker Desktop (on Windows with WSL 2) or Docker Engine + Compose v2, and ports 5432 and 8085–8086 free. Node.js is not needed for the Compose path. Both services run inside the shared stack started by `docker compose up -d --wait` above; `db/init` creates `user_management_db` and `map_db` (with PostGIS).

**Data:** each container applies its Prisma migrations on start. User Management seeds Alice, Bob, Carol and admin (password `password123`), the Alice–Bob friendship, Carol's enemy marker on Bob and wallet balances, but only while its users table is empty. Map has nothing to seed because locations are live data. See [`db/seed.md`](../db/seed.md).

**Mocks (`USE_MOCKS=true`):** User Management replaces Package Registry (registrations and raid definitions consistent with the seed). Map replaces User Management (relationships and profiles consistent with the seed). Events go to a transactional outbox and are logged instead of published to RabbitMQ.

**Verify:** import `postman/local.postman_environment.json` and run `postman/user-management-service.postman_collection.json` (30 requests) and `postman/map-service.postman_collection.json` (12 requests) top to bottom. Every request asserts its status and body, and both collections can run repeatedly against the same data. The Lab 1 smoke workflow runs them with Newman as well.

**Differences from the conventions:** PostgreSQL-only storage (no `STORAGE=memory`), and `Idempotency-Key` is enforced on mutating routes as the contract requires. Both are listed in [section 14 of the conventions](lab-1-conventions.md#14-known-deviations-from-the-lab-0-contract-in-lab-1). Private READMEs document the endpoints, configuration and error codes.

## Lab 1 — Running Sabina's services

Sabina's NestJS + Prisma services implement the **Lab 1 subset** of the [team Lab 1 conventions](lab-1-conventions.md) (§13). The [Lab 1 contract notes](lab-1-contract-sabina.md) list what differs from the Lab 0 contract above. `X-Mock-User-Id` selects a simulated caller (`X-Mock-Roles: admin` for a global admin); internal routes require `X-Service-Name`. Other services are mocked.

**Public Docker Hub images (versioned):**

- [`sabinapopescu/tamagotchi-monster-raid-service:0.1.2`](https://hub.docker.com/r/sabinapopescu/tamagotchi-monster-raid-service): REST on port 8087, database `raid_db` / `raid_user`
- [`sabinapopescu/tamagotchi-package-registry-service:0.1.0`](https://hub.docker.com/r/sabinapopescu/tamagotchi-package-registry-service): REST on port 8088, database `registry_db` / `registry_user`

**Requirements:** Docker Desktop (or Docker Engine + Compose v2), ports 8087–8088 free. Node.js is not required to run the images. Database passwords must use letters, digits and underscores only, as for the rest of the stack: the entrypoint puts them into `DATABASE_URL` without encoding.

**Environment:** `PORT`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `RUN_MIGRATIONS=true` and `AUTH_MODE=mock`. The entrypoint builds `DATABASE_URL`, runs `prisma migrate deploy`, then starts the service as a non-root user. Neither service seeds data; the Postman collections create what they need.

**Run with the team stack:** both services are in [docker-compose.yml](../docker-compose.yml) (`monster-raid-service`, `package-registry-service`) on the shared `postgres` with `RAID_DB_PASSWORD` / `REGISTRY_DB_PASSWORD` from `.env`:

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

**Verify:** import [`postman/package-registry-service.postman_collection.json`](../postman/package-registry-service.postman_collection.json) and [`postman/monster-raid-service.postman_collection.json`](../postman/monster-raid-service.postman_collection.json) with `postman/local.postman_environment.json` (`registry_base_url`, `raid_base_url`) and run each top to bottom. Every endpoint has a request with an example body and status/shape assertions. The collections can be re-run on the same database. GitHub Actions (Lab 1 smoke) runs both with Newman against the published images, after the Map collection. Monster Raid has no RabbitMQ in Lab 1, so its first request creates a raid through the temporary `POST /internal/v1/dev/raid-events`.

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

Vica's Go services implement the **Lab 1 subset** of the [team Lab 1 conventions](lab-1-conventions.md) (§13). The [Lab 1 contract notes](lab-1-contract-vica.md) list what differs from the Lab 0 contract above. `X-Mock-User-Id` selects a simulated caller; internal routes require `X-Service-Name`. With `USE_MOCKS=true`, User Management, Package Registry, Guild (for Notification) and Firebase are mocked; with `false`, real HTTP clients call the other services (Firebase stays a logging mock).

**Public Docker Hub images (public, versioned, linux/amd64 and linux/arm64):**

- [`nikvnln/tamagotchi-guild-service:0.1.1`](https://hub.docker.com/r/nikvnln/tamagotchi-guild-service): REST on port 8083, database `guild_db` / `guild_user`
- [`nikvnln/tamagotchi-notification-service:0.1.1`](https://hub.docker.com/r/nikvnln/tamagotchi-notification-service): REST on port 8084, database `notification_db` / `notification_user`

**Requirements:** Docker Desktop (or Docker Engine + Compose v2), ports 8083–8084 free (and 5432 for Postgres, or set `POSTGRES_HOST_PORT` in `.env`). Go is not required to run the images; Go 1.22+ only for `go run` from the private repositories. Database passwords: letters, digits and underscores.

**Environment:** `PORT`, `STORAGE` (`memory` or `postgres`), `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_SSLMODE`, `RUN_MIGRATIONS`, `USE_MOCKS`, `AUTH_MODE=mock`, `SEED_ON_START`, plus `USER_MANAGEMENT_URL` / `REGISTRY_URL` (Guild) and `GUILD_URL` (Notification) for the real clients. With Postgres, each service applies its SQL migrations (golang-migrate, embedded in the binary) on start. `GET /health` reports readiness, and the images have a `HEALTHCHECK`.

**Data:** with `SEED_ON_START=true`, and only while their tables are empty, Guild creates guild Founders `…00c1` (leader Alice, members Bob and Carol), and Notification puts Alice's friend request and battle challenge in Bob's inbox. Reference copies are [`db/seed/guild-service.sql`](../db/seed/guild-service.sql) and [`db/seed/notification-service.sql`](../db/seed/notification-service.sql).

**Run with the team stack:** both services are in [docker-compose.yml](../docker-compose.yml) (`guild-service`, `notification-service`) on the shared `postgres`, with `GUILD_DB_PASSWORD` / `NOTIFICATION_DB_PASSWORD` from `.env`:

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

**Verify:** run [`postman/guild-service.postman_collection.json`](../postman/guild-service.postman_collection.json) (31 requests) and [`postman/notification-service.postman_collection.json`](../postman/notification-service.postman_collection.json) (12 requests) top to bottom, against the seeded data. Each collection carries its own `base_url`, `user_id` and `admin_id` variables, so they work with or without `postman/local.postman_environment.json`. Every request asserts its status. Both collections can be re-run on the same database: the Guild flow leaves Founders as seeded. Notification has no RabbitMQ in Lab 1, so its events arrive through the temporary `POST /internal/v1/dev/events`.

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
The full rules are in [docs/lab-2-conventions.md](lab-2-conventions.md).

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
[docs/lab-2-contract-sabina.md](lab-2-contract-sabina.md)).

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

## Lab 2 — Vica's services behind the Gateway

Guild and Notification `0.3.0` follow the [Lab 2 conventions](lab-2-conventions.md). The details and what was verified are in the [Lab 2 contract notes](lab-2-contract-vica.md).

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

Mădălina's User Management and Map `0.3.0` follow the [Lab 2 conventions](lab-2-conventions.md). The details and what was verified are in the [Lab 2 contract notes](lab-2-contract-madalina.md).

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

## Lab 3 — Scaling up

Lab 3 runs every service as 2–3 replicas that register with a new Service
Discovery service. The Gateway spreads requests over them with round robin,
every caller has a circuit breaker, every component serves `GET /status` and
writes JSON logs, and Service Discovery alerts the team when a replica's load
becomes critical. The rules every owner implements, and the shared tasks
still to assign, are in [docs/lab-3-conventions.md](lab-3-conventions.md).
The Service Discovery repository is the one exception to the private-repo
rule above: the lab asks to invite the professor and all teammates.

## Lab 3 — Service Discovery, Gateway, User Management and Map

Service Discovery `0.4.1`, the Gateway `0.4.0` and User Management and Map `0.4.0` follow the [Lab 3 conventions](lab-3-conventions.md) (#56). The details and what was verified are in [Mădălina's Lab 3 contract notes](lab-3-contract-madalina.md).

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

Monster Raid and Package Registry `0.4.0` follow the Lab 3 conventions (CPR #55 / #56; both Service Discovery drafts are supported through `DISCOVERY_API`). The details and what was verified are in the [Lab 3 contract notes](lab-3-contract-sabina.md).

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

Battle and Tamagotchi `0.4.0` follow the [Lab 3 conventions](lab-3-conventions.md) (#56). The details and what was verified are in [Sava's Lab 3 contract notes](lab-3-contract-sava.md).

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

## Lab 3 — Vica's services with replicas

Guild and Notification `0.4.1` follow the Lab 3 conventions (CPR #55 / #56; both Service Discovery drafts are supported through `DISCOVERY_API`). The details and what was verified are in the [Lab 3 contract notes](lab-3-contract-vica.md).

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

## Lab 4 — Message broker

Lab 4 puts a message broker between the gateway and the services and between the services. The team contract is [docs/lab-4-conventions.md](lab-4-conventions.md); what Mădălina's parts implement and how they were verified is in [docs/lab-4-contract-madalina.md](lab-4-contract-madalina.md).

- **Message broker** ([MadalinaDev/message-broker](https://github.com/MadalinaDev/message-broker), Python, `0.5.0`, ports 8090 and 50051):
  - a queue per service for the gateway's requests;
  - service-to-service calls over HTTP and gRPC;
  - least-loaded routing, a circuit breaker per replica and rerouting to another replica;
  - topics with durable queues, a dead-letter channel and thread-per-request.
- **Gateway `0.5.0`:** routes through the broker, serves no `/internal` route, exports `/metrics`, and lets admins download every container's logs (`GET /api/v1/admin/logs`).
- **Service Discovery `0.5.0`:** registrations carry `grpc_port` and `topics`; `/metrics` exports every replica's load.
- **User Management and Map `0.5.0`:** they call each other over gRPC through the broker, publish their outbox events on topics, and Map subscribes to `friend.removed` and `enemy.unmarked`.
- **Monster Raid and Package Registry `0.5.0`** ([Sabina's Lab 4 notes](lab-4-contract-sabina.md)): gRPC through the broker both ways. Package Registry publishes raid activations and cancellations from its outbox, and Monster Raid creates and cancels raids from those topics and publishes `raid.started` and `raid.finished`.
- **Guild and Notification `0.5.0`** ([Vica's Lab 4 notes](lab-4-contract-vica.md)): gRPC through the broker both ways. Guild publishes `guild.invited` from its outbox; Notification subscribes to `friend.requested`, `users.nearby`, `guild.invited`, `raid.started` and `raid.finished` and turns them into inbox entries.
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

## Lab 5 — Sharding and replication

The endpoints, data formats and saga diagram of this section describe the running system and stay in the README: [Data layer](../README.md#data-layer-replication-cache-warehouse-and-sagas).

Lab 5 adds the data layer. The team contract is [docs/lab-5-conventions.md](lab-5-conventions.md). The endpoints, data formats and verification of Mădălina's parts are in [docs/lab-5-contract-madalina.md](lab-5-contract-madalina.md), Sabina's in [docs/lab-5-contract-sabina.md](lab-5-contract-sabina.md), Vica's in [docs/lab-5-contract-vica.md](lab-5-contract-vica.md), Sava's in [docs/lab-5-contract-sava.md](lab-5-contract-sava.md), and the walk-through for the demo is [docs/lab-5-demo.md](lab-5-demo.md).

| Grade | What | Where |
| --- | --- | --- |
| 2–3 | The architecture diagram and system map show the forgotten components and the cache, the data warehouse and the ETL service | [Architecture](../README.md#architecture), [system map](diagrams/system-map.html) |
| 4 | A data warehouse (Postgres, star schema `dw`) and an ETL service that loads it from every database every 60 s | `warehouse`, [MadalinaDev/etl-service](https://github.com/MadalinaDev/etl-service) |
| 5 | Replication with automatic failover: Patroni, one leader and two replicas (one synchronous), etcd, and the router `postgres` | [db/ha](../db/ha), [conventions §3](lab-5-conventions.md#3-the-database-cluster-replication-and-failover-grade-5) |
| 6 | Cache: common GETs, verified tokens and JWKS in the gateway, user lookups in the broker | [conventions §4](lab-5-conventions.md#4-the-cache-grades-6-and-7) |
| 7 | Three Redis nodes sharded by consistent hashing; research and comparison with Redis Cluster | [docs/lab-5-consistent-hashing.md](lab-5-consistent-hashing.md) |
| 8–9 | Account deletion as a saga coordinated by the message broker, with compensations, instead of 2PC | [conventions §6](lab-5-conventions.md#6-distributed-transactions-the-account-deletion-saga-grades-8-and-9) |
| 10 | Postman, diagrams, Docker Hub `0.6.0`, and the endpoints and data formats below | [postman/lab-5.postman_collection.json](../postman/lab-5.postman_collection.json) |

**What runs (new in Compose):**

- **The database cluster:**
  - `etcd`;
  - `pg-1`, `pg-2`, `pg-3` (`madalina060504/tamagotchi-postgres-ha:0.6.1`, multi-arch);
  - the router `postgres` (HAProxy: 5432 leader, 5433 replicas, 7000 stats, 8008 Patroni API).
- **The cache:** `cache-1`, `cache-2`, `cache-3` (Redis 7.4).
- **The warehouse:** `warehouse` (Postgres 16, port 5434).
- **The ETL service:** `etl-service` (`madalina060504/tamagotchi-etl-service:0.6.0`, port 8091).
- **New versions:** the gateway, the message broker, User Management, Map, Guild, Notification and Tamagotchi are `0.6.0`; Battle, Monster Raid and Package Registry are `0.6.1`. The other images are unchanged.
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
| Database nodes `pg-1..3` (Postgres + PostGIS + Patroni) | Mădălina | [`madalina060504/tamagotchi-postgres-ha:0.6.1`](https://hub.docker.com/r/madalina060504/tamagotchi-postgres-ha) | this repository, [db/ha](../db/ha) |
| Battle | Sava | [`ekkusuu/tamagotchi-battle-service:0.6.1`](https://hub.docker.com/r/ekkusuu/tamagotchi-battle-service) | [Ekkusuu/battle-service](https://github.com/Ekkusuu/battle-service) |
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

The `.env` file needs six new values: `REPLICATION_PASSWORD`, `PATRONI_API_PASSWORD`, `ETL_DB_PASSWORD`, `WAREHOUSE_DB_PASSWORD`, `WAREHOUSE_READER_PASSWORD` and `ETL_ADMIN_TOKEN` (see [.env.example](../.env.example)). The databases start empty on the new cluster; the old `pgdata` volume of Labs 1–4 is no longer used.
