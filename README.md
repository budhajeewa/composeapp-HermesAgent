# Hermes Agent Compose App

The Hermes Agent gateway: the Webapp served by the gateway in one rootless container via plain Compose. Gateway state keeps history across restarts in the data directory (`DATA_ROOT`, default `./data`); your files live in `./shared`. Unofficial, no wrappers, no lock-in.

## Try it

1. Copy `.env.example` to `.env`. The Webapp listener is pinned in `managed/config.yaml` (`webapp.enabled: true`, `webapp.host: 0.0.0.0`, `webapp.port: 9120`), mounted read-only through `HERMES_MANAGED_DIR`; `DATA_ROOT/config.yaml` keeps everything else. `DATA_ROOT` defaults to `./data` inside this folder; set it in `.env` to an absolute path to keep state elsewhere. Configure a sign-in provider (Nous Portal OAuth recommended; a password only on a trusted LAN).
2. Start it with `compose up -d` (or `podman compose up -d`) and open http://localhost:9120 (or your `PORT_WEBAPP`), then sign in with the configured provider. The port is published on `127.0.0.1` only. To publish it on a tailnet at `https://hermes.<your-tailnet>.ts.net/`, see [Tailscale](#tailscale).
3. Open the Webapp and confirm the gateway is up. Drop a file in `./shared` to share it with the agent (visible at `/shared` inside the container); the agent may write only where `HERMES_WRITE_SAFE_ROOT` allows (default `/opt/data:/shared`).
4. Restart the app (`compose restart`) and confirm state survived (gateway state lives in `DATA_ROOT`, your files in `./shared`).

## Configuration

`managed/config.yaml` is the tracked, read-only layer (`HERMES_MANAGED_DIR=/managed` in `compose.yaml`); its keys win over `DATA_ROOT/config.yaml`, which stays runtime state and is not in Git. Because `webapp.enabled`, `webapp.host`, `webapp.port` and `webapp.public_url` are managed, `hermes webapp` cannot change them: edit `managed/config.yaml` and recreate instead. The managed `webapp.public_url` expands `${HERMES_WEBAPP_PUBLIC_URL}` from `.env` (the gateway reads no environment variable directly for it). Sign-in providers are configured at runtime.

## Tailscale

Hermes can be published through a Tailscale Service, giving it the stable address `https://hermes.<your-tailnet>.ts.net/` with no port or path. This uses the host's Tailscale client and the existing `127.0.0.1:9120` port.

A Tailscale Service host must authenticate with a tagged identity (not a user account) and run Tailscale 1.86 or later. Adding a tag to a node removes the associated user account, so use a server or another node you are comfortable tagging.

1. In the Tailscale admin console, open **Services**, choose **Advertise** → **Define a Service**, and create a service named `hermes` with endpoint `tcp:443`. Its CLI name is `svc:hermes`.
2. Verify the host is tagged (`sudo tailscale status --json | jq '.Self.Tags'`) and advertise Hermes on the service:

   ```sh
   sudo tailscale serve --service=svc:hermes --https=443 http://127.0.0.1:9120
   ```

3. Approve the host under **Services** → **svc:hermes** → **Service hosts** if it is not auto-approved. If tailnet ACLs restrict access, allow devices to reach `svc:hermes` on port 443.
4. Set `HERMES_WEBAPP_PUBLIC_URL` in `.env` to `https://hermes.<your-tailnet>.ts.net`, then recreate the app so the container picks up the new environment:

   ```sh
   podman compose up -d
   ```

If Hermes was previously mounted at a subpath on the host's Tailscale Serve, remove that mount so the Service is the only route:

```sh
sudo tailscale serve --https=443 --set-path=/hermes off
```

Tailscale Serve reaches Hermes over the host loopback port at the root path, so no reverse proxy or trusted-proxy setting is required.

## Troubleshooting

Restart loop ending in `usermod -u 1000 hermes ... UID '1000' already exists (exit 4)` means the container user got remapped to 1000. The image must start as root (`user: "0:0"`) with `userns_mode: keep-id:uid=10000,gid=10000` so the stage2 hook can fix `/opt/data` ownership; mapping to 1000 collides with keep-id's injected passwd entry and boot fails. Restore `compose.yaml` and leave `HERMES_UID`/`HERMES_GID` unset.

Webapp unreachable on http://localhost:9120 (connection refused) while the container runs means the in-container bind is loopback: container loopback is not reachable from the host through published ports. Keep `webapp.host: 0.0.0.0` in `managed/config.yaml`.

If the Webapp refuses to start on a non-loopback bind, no sign-in provider is registered. Configure one (Nous Portal OAuth recommended; a password only on a trusted LAN), then recreate.

Connecting Hermes Mobile: keep the published port on `127.0.0.1` and front it with Tailscale Serve or Cloudflare Tunnel, then enter the `https://` URL in the app without the port. Never expose port 9120 directly as plain HTTP.

## Credits

App icon belongs to the [Hermes Agent project](https://github.com/NousResearch/hermes-agent). Hermes Agent itself is free software under the [MIT License](https://github.com/NousResearch/hermes-agent/blob/main/LICENSE).
