# 7. Deployment View

<!-- https://docs.arc42.org/section-7/ -->

<!-- arc42 tip: Document how software maps to hardware and infrastructure.
     Show all environments that matter architecturally (dev, staging, production).
     Infrastructure choices constrain many crosscutting concerns (scaling, auth, observability) — make them visible.
     Hardware experts should make infrastructure decisions; architects document the consequences. -->

## Infrastructure Level 1 — Production

<!-- tip: Show geographic locations, cloud regions, networks, and major infrastructure nodes.
     Annotate with SLAs, redundancy configuration, and instance/tier sizes where they affect architecture.
     Use swimlanes or nested subgraphs to separate network zones (public, private, data). -->

```mermaid
flowchart TB
    Users(["Users"])

    subgraph Internet["Internet"]
        Domain["concertjournal.de\n(reverse proxy / TLS)"]
    end

    subgraph NAS["Self-hosted (Synology NAS)"]
        subgraph Compose["docker compose --profile production"]
            App["app container\n(Spring Boot JAR + SPA static)\n:8080"]
            MySQL[("mysql:8.0 container\nvolume: mysql-data")]
        end
        Registry["Private registry\nregistry.wielandseb.app"]
        Prom["Prometheus\n(optional scraper)"]
    end

    Users --> Domain
    Domain -- "HTTPS → :8080" --> App
    App -- "JDBC :3306" --> MySQL
    Prom -- "GET /actuator/prometheus" --> App
    Registry -. "CI pulls/pushes\namd64 + arm64" .-> Compose
```

### Infrastructure Nodes

| Node | Technology | Purpose | Redundancy |
|---|---|---|---|
| Reverse proxy / TLS | Self-hosted (domain `concertjournal.de`, backend also via `api.concertjournal.de`) | TLS termination, routing to app | Single host |
| App | One Docker image: `eclipse-temurin:25-jre-alpine` + `ConcertJournalAPI.jar` + SPA `dist/` at `/app/static/`; `apk upgrade` at build keeps OS packages patched (Trivy gate) | Serves SPA and REST API same-origin on :8080 | Single instance; graceful shutdown; container healthcheck via `/actuator/health` |
| Database | `mysql:8.0` container, shared `mysql-data` volume | Persistent storage | None — single node (volume backup is the safety net) |
| Image registry | `registry.wielandseb.app` | Stores multi-arch CI-built images and is re-scanned weekly (Monday cron) for CVEs disclosed after a release | Self-hosted |

> Uncertainty: the exact production topology (unified same-origin container per `docker-compose.yml`
> profile `production` vs. split frontend/backend via `api.concertjournal.de`) is ambiguous in the
> repo — cookie code supports both (`SameSite=None` + `Domain=concertjournal.de` for split mode;
> `app.static.location` for unified mode). The `docker-compose.yml` in this repo is an **example** for
> local production-mode testing; the real production compose lives on the NAS (outside the repo) and
> pulls `registry.wielandseb.app/concertjournal:latest`.

## Infrastructure Level 2 — Development / Local

<!-- tip: Document the local dev setup if it differs from production.
     Call out intentional simplifications (single-node DB, no cache, no CDN).
     This helps developers understand what they are NOT testing locally. -->

```mermaid
flowchart LR
    Dev["Developer Machine"]

    subgraph Local["Local processes"]
        Vite["Vite dev server\n:3000 (HMR, native fs events)"]
    end

    subgraph Docker["docker compose --profile dev"]
        Backend["backend container\nspring-boot:run (hot reload)\n:8080"]
        DevDB[("mysql:8.0\nvolume: mysql-data (shared with prod test)")]
    end

    Dev -- "http://localhost:3000" --> Vite
    Vite -- "proxy /api → http://localhost:8080/api" --> Backend
    Backend -- "JDBC :3306" --> DevDB
```

Started via `./local-dev.sh`. Differences that could mask production bugs:

- No TLS and no reverse proxy locally — `Secure`/`SameSite` cookie behaviour is **not** testable in hybrid mode (dev profile explicitly uses `SameSite=None` + forced `Secure`, but on `http://localhost`).
- Full-Docker mode uses filesystem **polling** for HMR instead of native events — slower, but closer to prod file layout.
- Dev backend runs from mounted source (`./backend:/app`) with `spring-boot:run`, not the packaged JAR.

## CI/CD Pipeline

```mermaid
flowchart LR
    Push["Push / PR\n(backend/** or frontend/**)"] --> Detect["change-detection.yml\n(paths-filter: backend, frontend, docker)"]
    Detect -- "backend changed" --> B["backend-ci.yml\ntest (JaCoCo) → build image\n→ scan image"]
    Detect -- "frontend changed" --> F["frontend-ci.yml\nlint → vitest → build (tsc + vite)"]
    B --> E["e2e-smoke\nbuild unified image\n+ Trivy HIGH/CRITICAL gate\n(+ Playwright journey on main/ docker changes)"]
    F --> E
    E -- "main push only,\nafter e2e success" --> Pub["publish-artifacts\nversion tag (v{N}) + multi-arch push\n(amd64, arm64)"]
    Pub --> Registry[("registry.wielandseb.app")]
```

The image gate runs **pre-merge** on PRs touching backend, frontend or container files (previously it only ran post-merge), and no image is published unless `e2e-smoke` succeeded. Images are built from the root multi-stage `Dockerfile` (frontend build → backend build → production stage) with BuildKit caching against the private registry.
