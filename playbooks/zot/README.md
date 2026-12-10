# zot

Deploys [zot](https://zotregistry.dev) — a single-binary OCI container registry
with a built-in web UI — on the homelab NAS (`172.25.0.111`), behind the
existing homelab Traefik (`internal` network, `internal-https` entrypoint,
Let's Encrypt) at `https://registry.home.borgardt.me`.

**No authentication**: the registry is open for pull and push to anyone on the
LAN. The web UI at `https://registry.home.borgardt.me/` lists repositories and
tags; the registry API lives under `/v2/`.

## Usage from a LAN machine

```bash
docker tag  myimage:tag registry.home.borgardt.me/myimage:tag
docker push registry.home.borgardt.me/myimage:tag
docker pull registry.home.borgardt.me/myimage:tag
```

No `docker login` needed — pulls and pushes work anonymously.

## Run

```bash
./venv/bin/ansible-playbook -i inventories -l homelab \
  playbooks/zot/setup.yml
```

`become` (root) is required for the compose step: the fleet runs on **rootful
podman** and `/run/podman/podman.sock` is `root:root`. `aborgardt` has
`NOPASSWD:ALL` via `/etc/sudoers.d/aborgardt`, so no `--ask-become-pass` is
needed. The playbook points the `docker compose` CLI at that socket
(`docker_host:`), the same wiring as the `/usr/local/bin/podman-compose`
wrapper on the host. Stack/data dirs are created as `aborgardt` (the stacks
tree is user-owned); rendered files are `root:root`.

Optional vars (defaults in `setup.yml`; override in
`inventories/host_vars/homelab.yml` or via `-e`):

| var | default |
| --- | --- |
| `ZOT_HOST` | `registry.home.borgardt.me` |
| `ZOT_DATA_PATH` | `/media/2tb1/docker/stacks/zot` |
| `ZOT_IMAGE` | `ghcr.io/project-zot/zot:v2.1.24` |

## Notes

- Images are stored on the host under `/media/2tb1/docker/stacks/zot/data`
  (bind mount), config in `/media/2tb1/docker/stacks/zot/config.json`.
- Deleting tags does not free space immediately: zot garbage-collects on a
  delay (`gcDelay`/`gcInterval` in `config.json`); the mgmt API (enabled with
  the search extension) can trigger GC on demand.
- Like the other stacks there is no boot-time autostart: after a host reboot,
  re-run this playbook or `sudo podman-compose up -d` in the stack directory.
- DNS: `registry.home.borgardt.me` → `172.25.0.111` already exists in IONOS;
  the TLS certificate is issued by Traefik's Let's Encrypt DNS-01 challenge on
  first request.
