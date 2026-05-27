# Harbor

Harbor should run outside the Kind cluster as an external registry service.
Unlike Gitea, Harbor is not one simple container; the official installer creates
a Docker Compose stack with several containers such as core, portal, registry,
database, Redis, jobservice, and log services.

Use this folder to keep the Harbor installer configuration separate from the
Kind/MetalLB/BGP lab.

Harbor should use the external services network:

```text
lab-services
```

It should not be attached to:

```text
bgp-lab
```

## Install

Download the Harbor offline or online installer from the Harbor releases page,
extract it, and copy this file over the generated `harbor.yml`:

```bash
cp services/harbor/harbor.yml <extracted-harbor-installer>/harbor.yml
cp services/harbor/docker-compose.lab-services.yml <extracted-harbor-installer>/docker-compose.lab-services.yml
```

Create the external Docker network if it does not exist:

```bash
docker network create lab-services
```

Then from inside the extracted Harbor installer directory, run the installer:

```bash
./install.sh
```

After the installer generates Harbor's `docker-compose.yml`, attach the Harbor
stack to the external `lab-services` network:

```bash
docker compose -f docker-compose.yml -f docker-compose.lab-services.yml up -d
```

The config exposes Harbor on the Mac at:

```text
http://harbor.local:8088
```

For a quick local lab, add this to `/etc/hosts`:

```text
127.0.0.1 harbor.local
```

Kind can reach it through the Mac host port:

```text
http://host.docker.internal:8088
```

You can test from inside Kind with:

```bash
kubectl run curl-test \
  --rm -it \
  --image=curlimages/curl \
  --restart=Never \
  -- curl -I http://host.docker.internal:8088
```

The Harbor containers also share the same external Docker network as Gitea:

```text
lab-services
```

For anything beyond a private local lab, enable HTTPS and replace the placeholder
passwords in `harbor.yml`.
