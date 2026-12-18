# Hermes Agent Compose App

The Hermes Agent gateway: the Webapp served by the gateway in one rootless container via plain Compose. Gateway state keeps history across restarts in `./data`, your files live in `./shared`. Unofficial, no wrappers, no lock-in.

## Try it

1. Copy `.env.example` to `.env`. The Webapp listener is pinned in `managed/config.yaml` (`webapp.enabled: true`, `webapp.host: 0.0.0.0`, `webapp.port: 9120`), mounted read-only through `HERMES_MANAGED_DIR`; `data/config.yaml` keeps everything else. Configure a sign-in provider (Nous Portal OAuth recommended; a password only on a trusted LAN).
2. Start it with `compose up -d` (or `podman compose up -d`) and open http://localhost:9120 (or your `PORT_WEBAPP`), then sign in with the configured provider. The port is published on `127.0.0.1` only.
3. Open the Webapp and confirm the gateway is up. Drop a file in `./shared` to share it with the agent (visible at `/shared` inside the container); the agent may write only where `HERMES_WRITE_SAFE_ROOT` allows (default `/opt/data:/shared`).
4. Restart the app (`compose restart`) and confirm state survived (gateway state lives in `./data`, your files in `./shared`).

## Configuration

`managed/config.yaml` is the tracked, read-only layer (`HERMES_MANAGED_DIR=/managed` in `compose.yaml`); its keys win over `data/config.yaml`, which stays runtime state under `./data` and is not in Git. Because `webapp.enabled`, `webapp.host` and `webapp.port` are managed, `hermes webapp` cannot change them: edit `managed/config.yaml` and recreate instead. Sign-in providers and `webapp.public_url` are configured at runtime.

## Troubleshooting

Restart loop ending in `usermod -u 1000 hermes ... UID '1000' already exists (exit 4)` means the container user got remapped to 1000. The image must start as root (`user: "0:0"`) with `userns_mode: keep-id:uid=10000,gid=10000` so the stage2 hook can fix `/opt/data` ownership; mapping to 1000 collides with keep-id's injected passwd entry and boot fails. Restore `compose.yaml` and leave `HERMES_UID`/`HERMES_GID` unset.

Webapp unreachable on http://localhost:9120 (connection refused) while the container runs means the in-container bind is loopback: container loopback is not reachable from the host through published ports. Keep `webapp.host: 0.0.0.0` in `managed/config.yaml`.

If the Webapp refuses to start on a non-loopback bind, no sign-in provider is registered. Configure one (Nous Portal OAuth recommended; a password only on a trusted LAN), then recreate.

Connecting Hermes Mobile: keep the published port on `127.0.0.1` and front it with Tailscale Serve or Cloudflare Tunnel, then enter the `https://` URL in the app without the port. Never expose port 9120 directly as plain HTTP.

## Credits

App icon belongs to the [Hermes Agent project](https://github.com/NousResearch/hermes-agent). Hermes Agent itself is free software under the [MIT License](https://github.com/NousResearch/hermes-agent/blob/main/LICENSE).
