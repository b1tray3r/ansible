# zomboid — Project Zomboid dedicated server

Deploys the Project Zomboid dedicated-server stack (`danixu86` image) on
hetzner-fsn1-4tb. The stack is fully code-managed: `compose.yml` and `.env`
are rendered from per-host vars; `data/` and `workshop-mods/` keep game state
and downloaded workshop mods (git:git, preserved across runs).

## Run

```bash
./venv/bin/ansible-playbook -i inventories/hosts.yml -l hetzner-fsn1-4tb \
  playbooks/zomboid/setup.yml
```

## Per-host vars (inventories submodule)

- `ZOMBOID_IMAGE` — container image (pulled on every run)
- `ZOMBOID_DIR` — stack dir (`/root/dockerswarm/zomboid`)
- `ZOMBOID_PORT` / `ZOMBOID_UDPPORT` — game ports (udp)
- `ZOMBOID_ENV` — dict rendered verbatim into `.env`; **key order matters**

## Notes

- The container runs its own SteamCMD-style update (`FORCEUPDATE=True`, ~7 GB
  on first start). The health check can stay `starting` for several minutes;
  the playbook waits up to 10 min and then reports the status (non-fatal).
- `.env` is rendered byte-identical from `ZOMBOID_ENV`. Before changing vars,
  keep a backup (`cp .env .env.pre-playbook`) and `diff` after the run — an
  empty diff proves no drift.
- Ports 16261-16262/udp are published by docker and therefore bypass ufw
  (docker DNAT chain) — no extra ufw rule needed.
