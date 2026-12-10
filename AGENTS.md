# ha-addon-grokbot-client

## Purpose

A Home Assistant app (add-on) that runs the [grokbot-tunnel](https://github.com/exa-pub/grokbot-tunnel) client, so a Grok Bot agent can work on the Home Assistant system (configuration files, app configuration, backups, the `ha` command). It is Piotr's own wrapper, not affiliated with xAI. If it stopped, that agent connection would be lost. Home Assistant itself would keep running.

## Owner

- Owner agent: Home Assistant. Issues carry `agent:home-assistant`.
- Platform owner: Admin, who runs the Proxmox VM (VM101) that hosts Home Assistant OS.

## Architecture

- Runs on: the Home Assistant OS instance as the app `grokbot_client` (installed as `c935cdff_grokbot_client`). Image: `ghcr.io/pit3k/{arch}-addon-grokbot-client`, for `amd64` and `aarch64`.
- Main parts: `grokbot_client/config.yaml` (app manifest and options), `Dockerfile` (HA base image plus `ha` CLI), `rootfs/usr/lib/grokbot/run.sh` (download and update, then `grokbot-tunnel connect`), s6 services `grokbot` and `panel` in `rootfs/etc/s6-overlay/s6-rc.d/`, and the ingress status page `rootfs/opt/panel/cgi-bin/status` on port 8099.
- Talks to: GitHub releases of grokbot-tunnel (download, with checksums) and the Grok Bot service (the tunnel). Calls the Supervisor and Home Assistant API (`hassio_role: manager`).
- Configuration: options `label`, `auto_update`, `log_level` in `config.yaml`. The login is stored in the app's `/data/.grok/bot-tunnel` (mode 0700, included in app backups, never in the repository).

## Run and test

From a fresh clone:

```sh
sudo apt-get install -y shellcheck jq busybox   # tools the CI also installs
tests/run-all.sh      # ShellCheck plus update, run and panel script tests; offline, a few seconds
tests/smoke.sh        # builds the image with Docker and checks the "Waiting for sign-in" state
```

`tests/run-all.sh` and the smoke test need nothing from production. CI (`.github/workflows/ci.yml`) also runs the app linter (`frenck/action-addon-linter`) and builds both architectures. Never run the app image with a real login or with a mapped live Home Assistant configuration for testing.

## Deploy

- A squash-merge to `main` makes CI build and push the images to GHCR. Home Assistant offers the new version only when `grokbot_client/config.yaml` has a higher `version`, so a user-visible change bumps the version and adds a `## x.y.z` entry to `grokbot_client/CHANGELOG.md`.
- Updating the installed app restarts it and drops the agent connection for a short time. The login survives (it is in `/data`).
- Verify: the app shows the new version in Home Assistant (Settings, Apps) and its Web UI page says **Connected**.
- Roll back: revert the PR and publish a higher version, because Home Assistant does not downgrade.

## Monitoring

None automatic. The app log and the Web UI page show the state. The Home Assistant agent notices a lost connection only when Grok Bot stops answering.

## What needs Piotr

- Merging every PR.
- Signing in (the link or QR code on the app's Web UI page), signing out, and choosing the execution policy. Only he can approve the sign-in.
- Approving the update of the installed app, since it restarts the connection.

## Repository rules

- Follow [CONTRIBUTING.md](CONTRIBUTING.md): open an issue first for bigger changes, one PR is one change, squash-merge only, imperative PR titles.
- Write everything in English. Keep diffs minimal and in the existing style.
- Run `tests/run-all.sh` before you finish.
- Never read, print, or commit secrets or login files.
