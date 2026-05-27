# Gitea

Gitea runs outside the Kind cluster as an external Git service.

In this lab it replaces GitHub as the source repository for Argo CD:

```text
Argo CD inside Kind -> Gitea on Docker -> Helm chart in this repo
```

## Network

Gitea uses the shared external Docker network for lab services:

```bash
docker network create lab-services
```

It is intentionally separate from the BGP lab network:

```text
lab-services:
  - Gitea
  - Harbor

bgp-lab:
  - Kind nodes
  - FRR router
```

## Start

From the repo root:

```bash
docker compose -f services/gitea/docker-compose.yml up -d
```

Gitea will be available on the Mac at:

```text
http://localhost:3000
```

The Compose config also sets Gitea's advertised base URL to:

```text
http://gitea.local:3000
```

`localhost:3000` works immediately because Docker publishes the container port
to your Mac. `gitea.local:3000` only works after you add local name resolution.

To make `gitea.local` work in your browser, add this to `/etc/hosts`:

```text
127.0.0.1 gitea.local
```

The SSH port is exposed as:

```text
ssh://git@gitea.local:2222/<owner>/<repo>.git
```

## First Setup

Open:

```text
http://localhost:3000
```

Use the installer page to finish setup.

The Compose file uses SQLite:

```text
Database type: SQLite3
```

That is enough for a local lab. For a team or long-running server, use Postgres
instead.

## Push This Repo

After creating an empty repository in Gitea, add it as a remote:

```bash
git remote add gitea http://gitea.local:3000/<owner>/<repo>.git
git push gitea main
```

Or with SSH:

```bash
git remote add gitea ssh://git@gitea.local:2222/<owner>/<repo>.git
git push gitea main
```

## Use With Argo CD

Update the Argo CD application repo URL:

```yaml
repoURL: http://host.docker.internal:3000/<owner>/<repo>.git
```

Use `host.docker.internal` from inside Kind because Argo CD runs inside the
cluster and needs to reach the Gitea port exposed on the Mac.

The chart path stays the same:

```yaml
path: demo/demo-app-chart
```

## Stop

```bash
docker compose -f services/gitea/docker-compose.yml down
```

The named Docker volumes keep Gitea data and config:

```text
gitea_gitea-data
gitea_gitea-config
```
