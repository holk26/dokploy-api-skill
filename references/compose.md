# Docker Compose / Stack

## Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/compose.create` | POST | `name`, `environmentId`, `composeType` (`docker-compose`\|`stack`), `appName?`, `serverId?`, `composeFile?` | Create compose |
| `/compose.one` | GET | `composeId` | Get compose |
| `/compose.all` | GET | — | List all |
| `/compose.update` | POST | `composeId` + fields | Update |
| `/compose.remove` | POST | `composeId` | Delete |
| `/compose.start` | POST | `composeId` | Start stack |
| `/compose.stop` | POST | `composeId` | Stop stack |
| `/compose.deploy` | POST | `composeId` | Deploy |
| `/compose.redeploy` | POST | `composeId` | Redeploy |
| `/compose.cancelDeployment` | POST | `composeId` | Cancel deploy |
| `/compose.randomizeCompose` | POST | `composeId` | Randomize service names |
| `/compose.readLogs` | GET | `composeId`, `tail?`, `since?`, `search?` | Logs |

## Source Configuration

Similar to applications, compose supports Git providers and raw compose file:
- `compose.saveGithubProvider`
- `compose.saveGitlabProvider`
- `compose.saveBitbucketProvider`
- `compose.saveGiteaProvider`
- `compose.saveGitProvider`

## Key Fields

- `composeType`: `docker-compose` (single node) or `stack` (Swarm).
- `composeFile`: Raw docker-compose.yml content (when not using Git). **Leave empty when using GitHub as source** — Dokploy fetches it from the repo.
- `appName`: Used as stack/project name.
- `serverId`: **Required for actual deployment**. Without a server, status changes but containers don't run.

## Routing (Traefik)

Dokploy automatically configures Traefik routing based on domains configured via `/domain.create`. **Do NOT add manual Traefik labels** (`traefik.http.routers.*`, etc.) to your docker-compose.yml — Dokploy generates them internally.

To expose a service:
1. Ensure the service has `ports` declared in docker-compose.yml (e.g., `ports: ["80"]` or `ports: ["8000"]`).
2. Create a domain pointing to the compose with the matching port.
3. Dokploy handles the rest.
