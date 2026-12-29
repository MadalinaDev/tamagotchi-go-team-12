# Documentation index

The [README](../README.md) describes the system as it runs today. The files here are either conventions that are still in force or records of one lab. Where two pages disagree, the later lab wins.

## The current system

| File | What it covers |
| --- | --- |
| [lab-5-conventions.md](lab-5-conventions.md) | Database cluster and failover, cache, warehouse and ETL, sagas, what counts against a circuit breaker |
| [lab-5-consistent-hashing.md](lab-5-consistent-hashing.md) | Consistent hashing: research, the team's cache, comparison with Redis Cluster |
| [diagrams/](diagrams/) | The [interactive system map](diagrams/system-map.html), its SVG views and the scripts that generate them |

## Conventions still in force, partly replaced later

| File | Still applies | Replaced since |
| --- | --- | --- |
| [lab-4-conventions.md](lab-4-conventions.md) | Message broker, topics, dead letters, monitoring, log download | Which failures count against a breaker (Lab 5, section 7) |
| [lab-3-conventions.md](lab-3-conventions.md) | Replicas, Service Discovery, `GET /status`, JSON logs, alerts | Load balancing and breakers moved from the gateway to the broker (Lab 4) |
| [lab-2-conventions.md](lab-2-conventions.md) | Gateway identity headers, task timeout and concurrency limit, Guild chat | Service-to-service calls go through the broker, not the gateway (Lab 4) |
| [lab-1-conventions.md](lab-1-conventions.md) | Service ports, database names, seed IDs, repository layout | Mock authentication and mocked dependencies (Lab 2), the single Postgres (Lab 5) |

## Records

| Lab | Files |
| --- | --- |
| All | [lab-history.md](lab-history.md): the README sections of Labs 0–5 |
| Lab 0 | [lab-0-checklist.md](lab-0-checklist.md), [backlog.md](backlog.md) |
| Lab 1 | [lab-1-contract.md](lab-1-contract.md) (Sava), [lab-1-contract-madalina.md](lab-1-contract-madalina.md), [lab-1-contract-sabina.md](lab-1-contract-sabina.md), [lab-1-contract-vica.md](lab-1-contract-vica.md), [lab-1-audit.md](lab-1-audit.md) |
| Lab 2 | [lab-2-contract-madalina.md](lab-2-contract-madalina.md), [lab-2-contract-sabina.md](lab-2-contract-sabina.md), [lab-2-contract-vica.md](lab-2-contract-vica.md) |
| Lab 3 | [lab-3-contract-madalina.md](lab-3-contract-madalina.md), [lab-3-contract-sabina.md](lab-3-contract-sabina.md), [lab-3-contract-sava.md](lab-3-contract-sava.md), [lab-3-contract-vica.md](lab-3-contract-vica.md) |
| Lab 4 | [lab-4-contract-madalina.md](lab-4-contract-madalina.md), [lab-4-contract-sabina.md](lab-4-contract-sabina.md), [lab-4-contract-sava.md](lab-4-contract-sava.md), [lab-4-contract-vica.md](lab-4-contract-vica.md) |
| Lab 5 | [lab-5-contract-madalina.md](lab-5-contract-madalina.md), [lab-5-contract-sabina.md](lab-5-contract-sabina.md), [lab-5-contract-sava.md](lab-5-contract-sava.md), [lab-5-contract-vica.md](lab-5-contract-vica.md), [lab-5-demo.md](lab-5-demo.md) |

The per-lab contract pages record what a release added and how it was verified. Parts of them still describe current behaviour, for example the endpoints and data formats in the Lab 5 pages.
