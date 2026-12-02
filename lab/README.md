# Lab: running Plausible CE locally

The assessment uses only a local install. Do not point any testing at plausible.io or another person's installation.

## Requirements

- Docker Desktop (with Docker Compose)
- Git
- A CPU with SSE 4.2 (required by ClickHouse)

## Setup

```powershell
git clone https://github.com/plausible/community-edition lab/plausible-ce
cd lab/plausible-ce
git rev-parse HEAD
```

Record the commit hash and image versions in [VERSION.md](VERSION.md) so the assessment is tied to one exact version.

Create `lab/plausible-ce/.env`:

```
BASE_URL=http://localhost:8000
SECRET_KEY_BASE=<64 random bytes, base64>
HTTP_PORT=80
```

Create `lab/plausible-ce/compose.override.yml`:

```yaml
services:
  plausible:
    ports:
      - 127.0.0.1:8000:80
```

The port is bound to `127.0.0.1` so the lab is reachable only from this machine, not from the local network.

Start it, then open http://localhost:8000 and create the first user:

```powershell
docker compose up -d
```

Stop it with `docker compose down`. Add `-v` to also delete the data volumes.

`lab/plausible-ce/` is ignored by Git, so the upstream code and the `.env` secret are never committed here.
