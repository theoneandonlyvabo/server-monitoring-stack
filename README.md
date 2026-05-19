# go-observability-stack

Production-ready observability stack for Go/Echo applications. Extracted from [QIOS](https://github.com/theoneandonlyvabo/qios-web) infrastructure.

Plug-and-play setup for log aggregation, metrics scraping, and uptime monitoring — all containerized, all configured out of the box.

## Stack

| Component | Role | Port |
|---|---|---|
| [Prometheus](https://prometheus.io/) | Metrics scraping & storage | `9090` |
| [Loki](https://grafana.com/oss/loki/) | Log aggregation | `3100` |
| [Promtail](https://grafana.com/docs/loki/latest/send-data/promtail/) | Log shipping from Docker stdout | — |
| [Grafana](https://grafana.com/) | Visualization (Prometheus + Loki) | `3000` |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Endpoint uptime monitoring | `3001` |

## Architecture

```
Go/Echo App (Docker)
    │  stdout logs
    ▼
Promtail ──────────► Loki ──────────► Grafana
    │  (Docker socket)                    ▲
    │                                     │
App /metrics endpoint                     │
    │                                     │
    ▼                                     │
Prometheus ───────────────────────────────┘
```

Promtail reads container stdout via Docker socket. Only containers with label `logging: "promtail"` are scraped — everything else is ignored.

## Prerequisites

- Docker + Docker Compose v2
- Go/Echo app exposes `GET /metrics` in Prometheus format
  - Use [`echoprometheus`](https://github.com/labstack/echo/tree/master/middleware/echoprometheus) or `prometheus/client_golang`
- App container has label `logging: "promtail"` in its `docker-compose.yml`

## Setup

### 1. Create shared network

Run once on the host:

```bash
docker network create ${APP_NAME}-shared
```

Replace `${APP_NAME}` with whatever you set in `.env` (default: `myapp`).

### 2. Configure

```bash
cp .env.example .env
```

Edit `.env`:

```env
APP_NAME=myapp              # used for container names and network
APP_CONTAINER=server        # must match service name in your app's docker-compose.yml
APP_PORT=8080
APP_METRICS_PATH=/metrics
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=admin
GRAFANA_ROOT_URL=http://localhost:3000
```

### 3. Tag your app containers

In your app's `docker-compose.yml`, add to every service:

```yaml
services:
  server:
    labels:
      logging: "promtail"
    networks:
      - myapp-shared   # must match APP_NAME-shared

networks:
  myapp-shared:
    external: true
```

### 4. Start

```bash
docker compose up -d
```

## Access

| Service | URL | Default credentials |
|---|---|---|
| Grafana | http://localhost:3000 | `admin` / `admin` |
| Prometheus | http://localhost:9090 | — |
| Uptime Kuma | http://localhost:3001 | set on first login |
| Loki API | http://localhost:3100 | — |

Change Grafana password on first login.

## Querying logs in Grafana

Go to **Explore → Loki**.

Filter by container name:
```logql
{container="your-container-name"}
```

Filter by log level (if your app outputs structured logs):
```logql
{container="server"} |= "ERROR"
{container="server"} |= "WEBHOOK"
```

## Querying metrics in Prometheus

Go to **Explore → Prometheus**.

Check if app is up:
```promql
up{job="myapp-server"}
```

HTTP request rate (requires `echoprometheus`):
```promql
rate(echo_requests_total[5m])
```

## Retention

| Store | Default | Config |
|---|---|---|
| Loki logs | 7 days | `LOKI_RETENTION` in `.env` |
| Prometheus metrics | 15 days | `PROMETHEUS_RETENTION` in `.env` |

## Uptime Kuma

Open http://localhost:3001 and add monitors manually via the UI. Supports HTTP, TCP, ping, and more.

Recommended monitors for Go/Echo apps:
- `GET /health` — app health check
- `GET /metrics` — confirms Prometheus endpoint is live

## Notes

- Promtail reads logs from **all** containers with `logging: "promtail"` label, regardless of which Compose project they belong to. App stack and infra stack can be in separate `docker-compose.yml` files.
- `prometheus.yml` uses `envsubst` at startup to inject env vars — no manual file editing needed.
- Grafana datasources (Prometheus + Loki) are pre-provisioned. No manual setup required after first login.