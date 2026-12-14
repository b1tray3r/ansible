# zot

Deploys the zot OCI container registry behind Traefik with htpasswd basic
auth (multi-user) and per-repo access control, driven by per-host vars
(inventory group `zot_group`):

| Host               | URL                           | Runtime                                  | Storage                        |
|--------------------|-------------------------------|------------------------------------------|--------------------------------|
| `hetzner-fsn1-4tb` | https://oci.borgardt.me              | docker (`proxy` network, `websecure`)          | `/root/dockerswarm/zot`        |

The NAS registry (`homelab` → https://registry.home.borgardt.me) was removed
2026-12-12 — its images were migrated to registry.borgardt.me. The playbook
stays parameterized: re-add a host to `zot_group` with its own
`host_vars/<host>.yml` to run it there again.

`oci.borgardt.me` is the **public** name (renamed 2026-12-13 from
`registry.borgardt.me`) — needs a manual IONOS A record → `144.76.156.221`
(Hetzner, same box as sso/git.borgardt.me); until it propagates, the run's
readiness checks cannot resolve it.

Auth: htpasswd basic auth (bcrypt) for registry **and** UI, multi-user.
`accessControl` in config.json: every user in `ZOT_USERS` gets the actions
from their `actions` key — default read/create/update on all repos; set
`actions: [read]` for a readonly (pull-only) user. Users in
`ZOT_ADMIN_USERS` may also delete. Anonymous access is denied. Per-repo
rules: extend the `repositories` map in `templates/config.json`.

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

# Hetzner (registry.borgardt.me) — needs the IONOS A record first and root
# ssh access from the control machine (hetzner-fsn1-4tb = ansible_user root):
./venv/bin/ansible-playbook -i inventories/hosts.yml -l hetzner-fsn1-4tb \
    playbooks/zot/setup.yml
# (--ask-vault-pass only if other vaulted host_vars get referenced; the
# ZOT_* vars are plain and vault values decrypt lazily.)
```

## What it does

1. Renders `config.json` (storage + htpasswd auth + accessControl), the
   bcrypt `htpasswd` file and `compose.yml` into the stack dir.
2. Brings the stack up (`community.docker.docker_compose_v2`, `pull: always`,
   per-host `ZOT_DOCKER_HOST` socket, `remove_orphans`).
3. Waits until `/v2/` answers 401 unauthenticated and 200 with credentials.
4. Logs root `ZOT_CLI` in on the host (keeps `sudo push` workflows working).

## DNS (manual — IONOS GUI, never automated)

- `registry.borgardt.me` → A record `144.76.156.221` (Hetzner). The record
  exists but pointed at `217.160.0.18` (IONOS elastic-ssl, TLS error) until
  2026-12-12 — repoint it before the first Hetzner run.
- Let's Encrypt uses DNS-01 (IONOS API) — the certificate does not need the
  A record; only clients need it to resolve the name.

## Push workflow

zot is OCI-only (`docker push` → 415 MANIFEST_INVALID); push via podman.
After `podman login registry.borgardt.me` (the playbook does this on every
run):

```bash
podman tag <old>/<image>:<tag> registry.borgardt.me/<image>:<tag>
podman push registry.borgardt.me/<image>:<tag>
```

Notes:

- The htpasswd template re-hashes on every run (random bcrypt salt) — harmless.
- Adding a user: add to `ZOT_USERS` (+ `ZOT_ADMIN_USERS` if admin, +
  `actions: [read]` for readonly) in that host's host_vars, re-run.
- Registry users currently: `aborgardt` (admin), `egutsche` (Eugen Gutsche,
  readonly), `akniss` (Aleksej Kniss, readonly) on oci.borgardt.me.
  (Melanie Fuchs-Borgardt is opencloud-only, no registry account.)
- Multi-user per-repo ACLs / groups / OIDC: zot supports them via
  `accessControl` + LDAP/OpenID providers in config.json (see
  `project-zot/zot` examples) — extend `templates/config.json` as needed.