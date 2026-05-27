# External Lab Services

This folder is for services that run outside the Kind cluster.

The intended layout is:

```text
Docker network: lab-services
  - Gitea container
  - Harbor containers

Docker network: bgp-lab
  - Kind node containers
  - FRR router container
```

Do not attach Gitea or Harbor to `bgp-lab`. That network is reserved for the
Kind/FRR BGP lab.

Create the external services network once:

```bash
docker network create lab-services
```

Gitea can be started directly from this repo:

```bash
docker compose -f services/gitea/docker-compose.yml up -d
```

Harbor is different from Gitea: the official Harbor installer generates and
manages a multi-container Docker Compose stack from `harbor.yml`.
See `services/harbor/README.md`.

From the Kind cluster, reach these services through host ports first:

```text
Gitea:  http://host.docker.internal:3000
Harbor: http://host.docker.internal:8088
```

Later, you can add local DNS names such as:

```text
gitea.local  -> 127.0.0.1
harbor.local -> 127.0.0.1
```
