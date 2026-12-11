# podman-ping

Sets `net.ipv4.ping_group_range = 0 2147483647` on euterpe (`homelab`,
`172.25.0.111`) in `/etc/sysctl.d/60-ping-group-range.conf` and applies it
right away.

Containers run by rootless podman send pings through the host's ICMP ping
sockets. The kernel default (`1 0`) turns those off for every group, so pings
from containers fail. Homepage's `ping:` checks then show every service red,
even though the services are up. Rootful docker never hit this.

`hermes` (`172.25.0.200`) already has this value from its distro defaults, so
it isn't targeted.

## Run

```bash
./venv/bin/ansible-playbook -i inventories -l homelab playbooks/podman-ping/setup.yml
```
