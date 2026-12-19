# RGDPS Globe Server

Runs the Globed central server and game server on GitHub Actions, with:
- Cloudflare quick tunnel for the central server (`wss://...`)
- Playit agent tunnel for the game server
- Automatic re-queue before the 6-hour GitHub Actions timeout
- Persistent server data via Actions cache

## Required repository secrets

| Secret | Description |
|---|---|
| `PLAYIT_SECRET_KEY` | Playit agent secret key |
| `GH_PAT` | GitHub token that can trigger Actions workflows |
| `GAME_SERVER_ADDRESS` | Public Playit address, e.g. `udp://host.playit.gg:12345` |
| `GLOBED_GS_PASSWORD` | Optional internal game-server password |
| `GDPS_API_BASE_URL` | Optional GDPS API base URL |
| `GDPS_API_AUTH_TOKEN` | Optional GDPS API token |

## Manual trigger

Actions -> Globed Server -> Run workflow.
