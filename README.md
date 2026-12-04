# Hermes Agent Compose App

The Hermes Agent gateway: gateway API plus dashboard in one rootless container via plain Compose. Gateway state keeps history across restarts in `./data`, your files live in `./shared`. Unofficial, no wrappers, no lock-in.

## Try it

1. Copy `.env.example` to `.env`, set a dashboard password in `.env`, and generate a secret:
   ```sh
   openssl rand -base64 32  # paste into HERMES_DASHBOARD_BASIC_AUTH_SECRET
   ```
2. Start it with `compose up -d` (or `podman compose up -d`) and open http://localhost:9119 (or your `PORT_DASHBOARD`), then sign in with the dashboard username and password. The gateway API listens on http://localhost:8642 (or your `PORT_API`). Both are published on `127.0.0.1` only.
3. Open the dashboard and confirm the gateway is up. Drop a file in `./shared` to share it with the agent (visible at `/shared` inside the container); the agent may write only where `HERMES_WRITE_SAFE_ROOT` allows (default `/opt/data:/shared`).
4. Restart the app (`compose restart`) and confirm state survived (gateway state lives in `./data`, your files in `./shared`).

## Troubleshooting

Restart loop ending in `usermod -u 1000 hermes ... UID '1000' already exists (exit 4)` means the container user got remapped to 1000. The image must start as root (`user: "0:0"`) with `userns_mode: keep-id:uid=10000,gid=10000` so the stage2 hook can fix `/opt/data` ownership; mapping to 1000 collides with keep-id's injected passwd entry and boot fails. Restore `compose.yaml` and leave `HERMES_UID`/`HERMES_GID` unset.

Dashboard unreachable on http://localhost:9119 (connection refused) while the container runs means the in-container bind is loopback: container loopback is not reachable from the host through published ports. Keep `HERMES_DASHBOARD_HOST=0.0.0.0` in `.env`.

`Refusing to bind dashboard to 0.0.0.0` with no auth providers registered means the dashboard sign-in is missing. Set `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`, `_PASSWORD`, and `_SECRET` in `.env` (generate the secret with `openssl rand -base64 32`), then recreate. Verify the gate with `curl -s http://localhost:9119/api/status`.

## Credits

App icon belongs to the [Hermes Agent project](https://github.com/NousResearch/hermes-agent). Hermes Agent itself is free software under the [MIT License](https://github.com/NousResearch/hermes-agent/blob/main/LICENSE).
