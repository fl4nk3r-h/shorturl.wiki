# Local Setup

Get the project running on your own machine. Everything runs in Docker —
the app, Postgres, and Redis — so the only tool you need installed is
Docker itself.

---

## Prerequisites

| Tool | Why |
|---|---|
| Docker + Docker Compose | Runs everything — no local Java/Maven install needed |

Check what you have:

```bash
docker --version
docker compose version
```

---

## 1. Pull the base images (optional — Compose does this automatically)

You don't strictly need this step; `docker compose up` pulls anything
missing on its own. Useful if you want the images cached before you start,
or just want to see exactly what's being pulled:

```bash
docker pull postgres:16-alpine
docker pull redis:7-alpine
```

The app itself isn't pulled from a registry — Compose **builds** it locally
from the `Dockerfile` in this repo (multi-stage: Maven build stage, then a
slim JRE runtime image). That build happens automatically the first time
you run `docker compose up`, or explicitly:

```bash
docker compose build app
```

---

## 2. Set the one required environment variable

The app needs a salt for hashing IPs in click analytics (see the Threat
Model page for why raw IPs are never stored):

```bash
export IP_HASH_SALT=$(openssl rand -hex 16)
```

Compose picks this up automatically from your shell's environment (see
`IP_HASH_SALT` in `docker-compose.yml`). If you skip this step, it falls
back to a hardcoded dev value — fine for a quick test, not something to
leave in place.

---

## 3. Start everything

```bash
docker compose up --build
```

This brings up three containers, in the right order:

1. **postgres** — starts, and Compose waits for its healthcheck (`pg_isready`) to pass
2. **redis** — starts, and Compose waits for its healthcheck (`redis-cli ping`) to pass
3. **app** — only starts once both of the above report healthy, so it never
   races against a database that isn't accepting connections yet

Watch the logs for:

```
app-1  | Tomcat started on port(s): 8080
```

That means it's up at `http://localhost:8080`.

Run it in the background instead with `docker compose up --build -d`, and
check status with `docker compose ps`.

---

## 4. Test it

**Create a short URL:**

```bash
curl -X POST localhost:8080/api/v1/urls \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/some/very/long/url"}'
```

**Follow the redirect** (use the `code` from the response above):

```bash
curl -i localhost:8080/aB3xY9k
```

Expect a `302` with a `Location` header pointing at the original URL.

**Check it was cached** (optional — inspect Redis directly):

```bash
docker compose exec redis redis-cli GET url:aB3xY9k
```

---

## Rebuilding after a code change

Compose caches the build, so after editing source you need to rebuild the
`app` image explicitly rather than just restarting:

```bash
docker compose up --build app
```

---

## Stopping / resetting

```bash
docker compose down          # stop containers, keep Postgres data
docker compose down -v       # stop containers AND wipe the Postgres volume
```

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `app` container exits immediately, logs show a DB connection error | `app` started before `postgres`/`redis` were actually ready | Shouldn't happen — the healthcheck-gated `depends_on` exists specifically to prevent this. If it still does, run `docker compose logs postgres` and confirm its healthcheck is passing |
| `Port 5432 already in use` | A local Postgres install (outside Docker) already using that port | Stop it, or change the host-side port mapping in `docker-compose.yml` |
| `Port 8080 already in use` | Something else already bound to 8080 | Stop it, or change the `app` service's port mapping |
| Code changes don't show up | Forgot to rebuild the image | Run `docker compose up --build app` |
| curl to `/api/v1/urls` returns `400 Only http/https URLs are allowed` | Testing with a non-http(s) scheme on purpose | Working as intended — see the Threat Model page |