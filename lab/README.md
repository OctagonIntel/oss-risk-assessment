# Lab: running Plausible CE locally

The assessment uses only a local install. Do not point any testing at plausible.io or another person's installation.

## Setup

Requires Docker Desktop and Git.

```powershell
git clone https://github.com/plausible/community-edition lab/plausible-ce
cd lab/plausible-ce
git rev-parse HEAD
```

Record the commit hash and the image versions from `compose.yml` in [VERSION.md](VERSION.md) so the assessment is tied to one exact version. Then follow the Community Edition README to configure `.env` and start it with `docker compose up -d`.

`lab/plausible-ce/` is ignored by Git, so the upstream code is never committed here.
