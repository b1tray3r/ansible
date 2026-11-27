# kestra

Deploys Kestra (full image, all plugins) on the homelab NAS (`172.25.0.111`),
behind the existing homelab Traefik (`internal` network, `internal-https`
entrypoint, Let's Encrypt) at `https://kestra.home.borgardt.me`.

Flows are **git-backed**: the playbook only bootstraps a `system/git-sync`
flow that pulls workload flows from `git.borgardt.me/aborgardt/kestra`
(`flows/homelab/`) into the `homelab` namespace every 5 minutes. To change a
flow, edit the kestra repo and push — not this playbook.

## Prerequisites

1. Forgejo repo `aborgardt/kestra` exists and is pushed (see that repo's README).
2. Basic-auth credential for Forgejo account `luna` (service account) with read
   access to the repo → vault var `KESTRA_GIT_TOKEN`. git-sync authenticates as
   `username: luna` + this value as the password (see `files/git-sync.yml`).
3. ntfy access token for topic `luna` → vault var `KESTRA_NTFY_TOKEN`
   (Bearer auth; account `luna`).

## Required vaulted vars (`inventories/host_vars/homelab.yml`)

```yaml
KESTRA_AUTH_USER: admin@home.borgardt.me
KESTRA_AUTH_PASS: <strong pw: >=8, upper+lower+digit+special>
KESTRA_GIT_TOKEN: <forgejo read token>
KESTRA_NTFY_TOKEN: <ntfy token>
# optional overrides: KESTRA_HOST, KESTRA_DATA_PATH, KESTRA_IMAGE
```

## Run

```bash
just syntax kestra/setup            # syntax check
./venv/bin/ansible-playbook -i inventories -l homelab \
    playbooks/kestra/setup.yml --ask-vault-pass
```

## What it does

1. Renders `compose.yml` to `/media/2tb1/docker/stacks/kestra/`.
2. Brings the stack up with `community.docker.docker_compose_v2` (`pull: always`).
3. Waits for the authenticated API.
4. Creates/updates the `system/git-sync` flow and triggers it once.
5. Pushes an ntfy completion notice.

Secrets reach flows as base64 env vars `SECRET_GIT_TOKEN` / `SECRET_NTFY_TOKEN`,
referenced in flows as `{{ secret('GIT_TOKEN') }}` / `{{ secret('NTFY_TOKEN') }}`.
