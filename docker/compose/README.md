# Standalone container stack

Production-style Compose stack built from this checkout's `docker/Dockerfile` (`final` target, uWSGI).
The `development/` compose files remain the dev environment (`invoke start`); this directory is for
running the built image.

| Service | Image | Notes |
|---|---|---|
| `nautobot` | `local/nautobot:<tag>-py<ver>` | Runs migrations (`post_upgrade`) on start; HTTP 8080, HTTPS 8443 (self-signed) |
| `celery_worker` | same | Skips init; starts after `nautobot` is healthy |
| `celery_beat` | same | Skips init; heartbeat healthcheck |
| `db` | `postgres:17.6-alpine` | Volume `pgdata` |
| `redis` | `redis:7.4.12-alpine` | Password-protected, AOF on, volume `redis` |

## Usage

```sh
cd docker/compose
cp .env.example .env        # replace every CHANGE_ME
docker compose up -d --build
docker compose ps           # wait for nautobot to be (healthy); first start runs all migrations
docker compose exec nautobot nautobot-server createsuperuser   # if NAUTOBOT_CREATE_SUPERUSER=false
```

Ports bind to `127.0.0.1` by default; set `NAUTOBOT_BIND_ADDR=0.0.0.0` and `NAUTOBOT_ALLOWED_HOSTS` to expose.

## Teardown

```sh
docker compose down          # stop, keep volumes
docker compose down -v       # stop and delete pgdata/redis/media volumes
docker image rm local/nautobot:local-py3.12
```

## Pins

Python, Postgres and Redis tags are set in `.env` (`PYTHON_VER`, `POSTGRES_IMAGE_TAG`, `REDIS_IMAGE_TAG`).
Python dependencies come from `poetry.lock`; Poetry itself is pinned via `POETRY_VERSION` in the Dockerfile.
