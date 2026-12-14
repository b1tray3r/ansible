# timeflow

Timeflow time-tracking app (backend + frontend + MCP + DB).

Converted from the homelab compose stack into an ansible playbook. Rootless
podman runs as user `luna` on the NAS (172.25.0.111); the compose file renders
from `templates/compose.yml.j2` into `/media/2tb1/docker/stacks/timeflow/`.
The stack's `.env` stays host-only (mode 0600) and is referenced by the compose
file.

## Run

```bash
ansible-playbook -i inventories/hosts.yml playbooks/timeflow/setup.yml
```

Image tag(s): see the image vars in `inventories/host_vars/homelab.yml`.
