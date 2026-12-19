# RGDPS Globe Server

Runs the Globed central server and game server on GitHub Actions, with:
- Cloudflare quick tunnel for the central server (`wss://...`)
- Portwarp tunnel for the game server (`tcp+udp` on local port `15815`, matching the public port)
- Automatic re-queue before the 6-hour GitHub Actions timeout
- Persistent server data via Actions cache

## Required repository secrets

| Secret | Description |
|---|---|
| `PORTWARP_AUTH` | Base64-encoded `tar.gz` of the Portwarp CLI `~/.portwarp` login folder |
| `GH_PAT` | GitHub token that can trigger Actions workflows |
| `GAME_SERVER_ADDRESS` | Public Portwarp address from the tunnel dashboard, e.g. `udp://host.pwrp.cc:12345` |
| `GLOBED_GS_PASSWORD` | Optional internal game-server password |
| `GDPS_API_BASE_URL` | Optional GDPS API base URL |
| `GDPS_API_AUTH_TOKEN` | Optional GDPS API token |

## Portwarp setup

1. Create a free account at https://portwarp.com.
2. Create a tunnel in the dashboard:
   - Protocol: `UDP + TCP` (or UDP)
   - Local port: `15815`
   - Enable the tunnel and copy its public address into `GAME_SERVER_ADDRESS`.
3. On a machine with a browser:
   ```bash
   curl -fsSL https://portwarp.com/download/install.sh | bash
   pwrp login
   pwrp tunnels
   pwrp connect --all --save --detach
   ```
4. Save the login state as the `PORTWARP_AUTH` secret:
   ```bash
   tar -czf - -C "$HOME" .portwarp | base64 -w0
   ```

## Manual trigger

Actions -> Globed Server -> Run workflow.
