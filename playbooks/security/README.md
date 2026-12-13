# security — server security assessment

Read-only assessment: `assess.yml` checks sshd hardening, the per-user access
audit, firewall, pending updates, listening ports and fail2ban/unattended-
upgrades. Nothing is changed. Per-host report goes to stdout and to
`reports/security-<host>.txt` on the control node.

## Run

From the control node (`.200`), with the repo venv:

    ./venv/bin/ansible-playbook -i inventories/hosts.yml playbooks/security/assess.yml

Default group is `harden_group` (hetzner-fsn1-4tb, ionos-vps-linux-m).
`-l` intersects with the play's hosts — to run on specific hosts, set the
group and limit together:

    # homelab + hermes (both are in fuchsbau):
    ./venv/bin/ansible-playbook -i inventories/hosts.yml \
      -e security_group=fuchsbau -l homelab,hermes \
      playbooks/security/assess.yml

    # any single-host group:
    ./venv/bin/ansible-playbook -i inventories/hosts.yml \
      -e security_group=homelab_group playbooks/security/assess.yml

## The access audit ("right hand access")

Every login account (real shell, not nologin/false) is listed with:

- `ssh-keys` — entries in that account's `authorized_keys`
- `sudo` — membership of sudo/wheel/admin
- `password` — `passwd -S` state (P = password set, L = locked, NP = none)

Flagged as WARN:

- account with **no ssh key** but a password → password-only login
- account with **sudo but no ssh key**
- root without an ssh key
- sshd: PasswordAuthentication yes / PermitRootLogin yes / empty passwords /
  X11 on / MaxAuthTries >= 6
- ufw inactive, empty nftables ruleset, fail2ban not active
- listeners on all interfaces (0.0.0.0 / [::])

> Interpretation note: "right hand access" is read as *the access each account
> actually has* — key-based ssh and sudo. Confirm with Alexander whether a
> different meaning was intended (e.g. "rightful" access = over-provisioned
> accounts, or manual/hand-added access vs ansible-managed).

## Notes

- `hetzner-fsn1-4tb` needs root ssh from the control node first (same blocker
  as the zot registry — see the board card "zot registry: .200 access +
  Hetzner deploy"). Until then it reports UNREACHABLE.
- `become: true` everywhere; hosts without `sshd`/`ufw`/`apt` degrade to
  "unavailable"/"absent" lines instead of failing the run.