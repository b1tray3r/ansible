# zot

Deploys the zot OCI container registry behind Traefik with htpasswd basic
auth (multi-user) and per-repo access control. **Two deployments**, driven by
per-host vars (inventory group `zot_group`):

| Host               | URL                           | Runtime                                  | Storage                        |
|--------------------|-------------------------------|------------------------------------------|--------------------------------|
| `homelab` (NAS)    | https://registry.home.borgardt.me | podman (`internal` network, `internal-https`) | `/media/2tb1/docker/stacks/zot` |
| `hetzner-fsn1-4tb` | https://registry.borgardt.me       | docker (default network, `websecure`)          | `/root/dockerswarm/zot`        |

`registry.home.borgardt.me` resolves via the AdGuard wildcard to the NAS
(172.25.0.111). `registry.borgardt.me` is the **public** name — needs a manual
IONOS A record → `144.76.156.221` (Hetzner, same box as sso/git.borgardt.me);
until then the Hetzner run's readiness checks cannot resolve it.

Both run the same image/users/policies but have **separate storage** (two
registries). The NAS deploy takes over the stack dir of the earlier Kestra
`stack-zot` flow (that flow is superseded).

Auth: htpasswd basic auth (bcrypt) for registry **and** UI, multi-user.
`accessControl` in config.json: every user in `ZOT_USERS` gets
read/create/update on all repos; users in `ZOT_ADMIN_USERS` may also delete.
Anonymous access is denied. Per-repo rules: extend the `repositories` map in
`templates/config.json`.

## Required vars (`inventories/host_vars/<host>.yml`)

```yaml
ZOT_IMAGE: ghcr.io/project-zot/zot:v2.1.24
ZOT_DATA_PATH: <stack dir>
ZOT_HOSTS:                      # traefik router hostnames
  - registry.borgardt.me
ZOT_LOGIN_HOST: registry.borgardt.me
ZOT_USERS:            # list of {name, password}; add entries for more users
  - name: aborgardt
    password: <pw>
ZOT_ADMIN_USERS: [aborgardt]
# runtime conventions differ per host:
ZOT_DOCKER_HOST: unix:///var/run/docker.sock   # podman.sock on the NAS
ZOT_CLI: docker                                # podman on the NAS
ZOT_TRAEFIK_ENTRYPOINT: websecure              # internal-https on the NAS
ZOT_TRAEFIK_NETWORK: ""                        # internal on the NAS
ZOT_TRAEFIK_TLS_OPTIONS: ""                    # default on the NAS
```

## Run

```bash
# one-time setup on a new control machine:
python3 -m venv venv && ./venv/bin/pip install ansible bcrypt   # community.docker ships with ansible
# the inventory's fuchsbau group expects ~/.ssh/id_borgardt.me; alias your key if missing:
ln -s ~/.ssh/id_ed25519 ~/.ssh/id_borgardt.me

# NAS (registry.home.borgardt.me) — from any fuchsbau machine:
./venv/bin/ansible-playbook -i inventories/hosts.yml -l homelab \
    playbooks/zot/setup.yml

# Hetzner (registry.borgardt.me) — needs the IONOS A record first, and the
# vault password (the hetzner host_vars are vaulted):
ansible-playbook -i inventories/hosts.yml -l hetzner-fsn1-4tb \
    --ask-vault-pass playbooks/zot/setup.yml
```

## What it does

1. Renders `config.json` (storage + htpasswd auth + accessControl), the
   bcrypt `htpasswd` file and `compose.yml` into the stack dir.
2. Brings the stack up (`community.docker.docker_compose_v2`, `pull: always`,
   per-host `ZOT_DOCKER_HOST` socket, `remove_orphans`).
3. Waits until `/v2/` answers 401 unauthenticated and 200 with credentials.
4. Logs root `ZOT_CLI` in on the host (keeps `sudo push` workflows working).

## DNS (manual — IONOS GUI, never automated)

- `registry.borgardt.me` → A record `144.76.156.221` (Hetzner) — **missing
  so far**; add it before the first Hetzner run.
- `registry.home.borgardt.me` → already resolves via the AdGuard wildcard
  (→ 172.25.0.111).
- Let's Encrypt uses DNS-01 (IONOS API) on both traefiks — the certificate
  does not need the A record; only clients need it to resolve the name.

## Push workflow

zot is OCI-only (`docker push` → 415 MANIFEST_INVALID); push via podman.
After `sudo podman login registry.home.borgardt.me` (the playbook does this
on every run):

```bash
docker save <image:tag> | ssh aborgardt@172.25.0.111 \
  'sudo podman load && sudo podman push <image:tag>'
```

Notes:

- The htpasswd template re-hashes on every run (random bcrypt salt) — harmless.
- Adding a user: add to `ZOT_USERS` (+ `ZOT_ADMIN_USERS` if admin) in that
  host's host_vars, re-run.
- Registry users currently: `aborgardt` (admin), `egutsche` (Eugen Gutsche),
  `akniss` (Aleksej Kniss) — on both registries. (Melanie Fuchs-Borgardt is
  opencloud-only, no registry account.)
- Multi-user per-repo ACLs / groups / OIDC: zot supports them via
  `accessControl` + LDAP/OpenID providers in config.json (see
  `project-zot/zot` examples) — extend `templates/config.json` as needed.