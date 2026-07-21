# Troubleshooting Guide

> For the full local setup walkthrough (including Windows/WSL2), see
> [docs/SETUP_GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/SETUP_GUIDE.md).
> Docker Compose provisions **infrastructure only** — Postgres, Redis, Kafka, and the
> observability stack. The three application services (`auth-service`,
> `platform-core-service`, `inference-service`) and the frontend run **natively** on the
> host in local development.

## Infrastructure Issues

### Issue: Infrastructure containers fail to start

**Symptoms**: `docker compose -f docker-compose-local.yml up` fails, containers exit
immediately.

**Solutions**:
1. Check logs for the specific container: `docker compose -f docker-compose-local.yml logs <container-name>` (e.g. `postgres`, `redis`, `kafka`)
2. Verify environment variables: `docker compose -f docker-compose-local.yml config`
3. Check port conflicts: `lsof -i :5432` / `:6379` / `:9093` (Postgres / Redis / Kafka host ports)
4. Check container health: `docker compose -f docker-compose-local.yml ps`
5. Clean and restart: `docker compose -f docker-compose-local.yml down && docker compose -f docker-compose-local.yml up -d postgres redis`

### Issue: Database connection errors

**Symptoms**: An application service logs "could not connect to PostgreSQL" on startup.

**Solutions**:
1. Verify Postgres is healthy: `docker compose -f docker-compose-local.yml ps postgres` — must show **healthy**, not just "running"
2. Confirm the service's own `.env` points at `localhost` (not `postgres` — that Docker-internal hostname only resolves *inside* the compose network, and application services run natively): `grep -E "HOST|PORT" services/auth-service/.env`
3. Verify `POSTGRES_HOST=localhost` in `infrastructure/databases/migrations/postgres/alembic/.env` if the error is coming from a migration run
4. Check Postgres logs: `docker compose -f docker-compose-local.yml logs postgres`
5. Re-run migrations if the schema looks incomplete: `./scripts/migrate.sh all upgrade`

### Issue: Redis connection errors

**Symptoms**: A service logs "Error connecting to Redis".

**Solutions**:
1. Verify Redis is running: `docker compose -f docker-compose-local.yml ps redis`
2. Test the connection directly: `docker compose -f docker-compose-local.yml exec redis redis-cli --no-auth-warning -a "$REDIS_PASSWORD" ping` (expect `PONG`)
3. Confirm `REDIS_PASSWORD` matches between the root `.env` and each service's `.env`
4. Confirm the service's `.env` uses `REDIS_HOST=localhost` (same native-vs-container caveat as Postgres above)

### Issue: Kafka connection issues

**Symptoms**: `inference-service` or a `kafka-consumers` consumer cannot connect to Kafka.

**Solutions**:
1. The Kafka container's **host** port is `9093` (not the default `9092`) — confirm `KAFKA_SERVER=localhost:9093` in the relevant service's `.env`
2. Check broker health: `docker compose -f docker-compose-local.yml logs kafka`
3. Confirm `zookeeper` is healthy first — Kafka depends on it

### Issue: Postgres volume / "no such file or directory" for pg_data

The default `docker-compose-local.yml` uses a Docker-managed named volume (no host bind
mount), so this shouldn't occur out of the box. If you see it, a compose override is
likely using a bind mount — create the host directory referenced in that override's
`volumes.postgres-data.driver_opts.device` before starting Postgres, e.g.:

```bash
mkdir -p /home/ubuntu/ai4i-v/volumes/pg_data
```

## Application Service Issues

### Issue: A service won't start / crashes on startup

**Solutions**:
1. Confirm it's ready: each service logs `Application startup complete` when healthy.
   Verify via its Swagger UI: `http://localhost:8081/docs` (auth-service),
   `http://localhost:8095/docs` (platform-core-service), `http://localhost:8090/docs`
   (inference-service)
2. Check its `/health` endpoint:
   ```bash
   curl http://localhost:8081/health   # auth-service
   curl http://localhost:8095/health   # platform-core-service
   curl http://localhost:8090/health   # inference-service
   ```
3. Confirm its dependencies are reachable — Postgres/Redis (see Infrastructure Issues
   above) and, for platform-core/inference-service, the upstream service URLs:
   `AUTH_SERVICE_URL=http://localhost:8081` (platform-core's `.env`),
   `MODEL_MANAGEMENT_SERVICE_URL=http://localhost:8095` (inference-service's `.env`)
4. Check the terminal running that service directly — there is no separate log file;
   application logs print to stdout in the terminal where you ran `uvicorn`/`python main.py`

### Issue: Default admin login not working

Use the seeded credentials: **Username** `admin`, **Email**
`admin@ai4inclusion.org`, **Password** the value of `ADMIN_PASSWORD` in your root `.env`.

If login still fails:
1. Confirm auth-service is healthy: `curl http://localhost:8081/health`
2. Re-run migrations to recreate the seeded admin user: `./scripts/migrate.sh all upgrade`
3. Check auth-service's terminal output for the specific rejection reason (e.g. wrong
   tenant status, inactive account)

### Issue: Frontend API calls fail (Windows)

**Cause**: the frontend, application services, and Docker must all run inside the **same
WSL2 environment** so they share one `localhost` network — mixing PowerShell/CMD and WSL
processes breaks this.

**Fix**: stop anything started outside WSL, open a WSL terminal, and start Docker infra,
migrations, the Python services, and `npm run dev` all from there. Then verify with the
three `/health` checks above.

## Inference Issues

All task types (NMT, ASR, TTS, NER, OCR, transliteration, language detection, speaker/
language/audio diarization, LLM chat) are served by the single `inference-service` — there
is no separate `asr-service`/`tts-service`/`nmt-service` container to check individually.

### Issue: Inference calls fail with a connection/endpoint error

**Cause**: the target service's `endpoint` field is blank. Seed migrations don't
automatically populate `TRITON_ENDPOINT_*` values, so every seeded service starts with no
backend configured.

**Fix**: set the endpoint once the corresponding model server is running, either via
`PATCH /api/v1/services` (platform-core-service) or by setting the matching
`TRITON_ENDPOINT_*` variable in the root `.env` before your next fresh migration run. See
[docs/SETUP_GUIDE.md — Step 10](https://github.com/COSS-India/ai4i-core/blob/master/docs/SETUP_GUIDE.md#step-10-configure-inference-service-endpoints-required-if-not-set-before-migrations).

### Issue: 401 on every request

**Solutions**:
1. Confirm the `Authorization: Bearer <token-or-api-key>` header is present
2. For a JWT: confirm it hasn't expired (access tokens are short-lived, ~60 min) —
   use `/auth/refresh`
3. For an API key: confirm it's active and not expired in auth-service
4. Check that the gateway can reach auth-service's `/auth/validate` — a forward-auth
   failure there surfaces as a 401/403 at the gateway regardless of the service behind it

### Issue: 429 Too Many Requests

Rate limiting is enforced by the **APISIX gateway**, not by any service in this
repository — the limit values are gateway configuration, external to this codebase.
If you're hitting 429s locally without a gateway in front of the services, check whether
you're calling through the intended entry point or check the Pay-Per-Use quota state for
the tenant (`X-Quota-Exhausted` / `X-Budget-Exhausted` response headers indicate a PPU
quota/budget block rather than a gateway rate limit).

## Where to Look Next

- Full setup + Windows/WSL2 walkthrough: [docs/SETUP_GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/SETUP_GUIDE.md)
- Docker Compose container/port reference: [docs/DOCKER-COMPOSE-LOCAL-REFERENCE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/DOCKER-COMPOSE-LOCAL-REFERENCE.md)
- Architecture and request-flow reference: [docs/architecture/00-overview.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/00-overview.md)
- File an issue: [GitHub Issues](https://github.com/COSS-India/ai4i-core/issues)
