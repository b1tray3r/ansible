# radiance

Runs Radiance (`stilldeadcode/radiance`, OpenAI-compatible LLM server) on the
`hermes` box (`172.25.0.200`, AMD gfx1201) as a rootless podman quadlet
owned by `luna`. It listens on `:8083` (host network; port set in `radiance.yaml`).

## Run

```bash
./venv/bin/ansible-playbook -i inventories -l hermes playbooks/radiance/setup.yml
```

## What it does

1. Installs `crun`. Under `runc`, `GroupAdd=keep-groups` is ignored, so the
   container cannot open `/dev/kfd`. Radiance then falls back to the CPU and
   fails at startup with `invalid argument`.
2. Lifts luna's memlock limit: `limits.d` for shells, a `user@<uid>` drop-in
   for boot, and `prlimit` on the running user manager so nothing restarts.
3. Writes `~luna/.config/containers/systemd/radiance-qwen4.container` and
   starts `radiance-qwen4.service` (user unit, restarts always, starts on boot
   through linger).
4. Waits for `/health` to return 200.

Before step 3 it checks that luna's running user manager has the `render` and
`video` groups. A manager started before luna joined those groups passes only
gid 901 to its containers, and radiance then runs on the CPU. When the check
fails, restart `user@901` or reboot, then rerun.

## Not managed here

`/data/radiance/{.env,radiance.yaml,models/}`: the API key, the engine config
and the model weights. A model or config change needs only
`systemctl --user restart radiance-qwen4` as luna.

Resizable BAR is off (the board can't enable it), so the startup log warns
`small-bar`. Expect that warning.
