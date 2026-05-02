# Settings & Admin

## Settings Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/settings.read` | GET | — | Get server settings |
| `/settings.update` | POST | `...` | Update settings |
| `/settings.reloadTraefik` | POST | — | Reload Traefik config |
| `/settings.cleanDockerBuilder` | POST | — | Prune Docker build cache |
| `/settings.cleanDockerImages` | POST | — | Prune unused images |
| `/settings.cleanDockerContainers` | POST | — | Prune stopped containers |
| `/settings.cleanDockerVolumes` | POST | — | Prune unused volumes |
| `/settings.cleanDockerNetworks` | POST | — | Prune unused networks |
| `/settings.cleanAll` | POST | — | Full Docker cleanup |
| `/settings.getOpenApiDocument` | GET | — | Get OpenAPI spec (requires auth) |

## Admin Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/admin.setupMonitoring` | POST | `metricsConfig` | Configure monitoring |
| `/admin.readMonitoring` | GET | — | Read monitoring config |
| `/admin.getStats` | GET | — | Server stats |
| `/admin.getArchives` | GET | — | List archived projects |

## Monitoring Config

```json
{
  "metricsConfig": {
    "server": {
      "refreshRate": 5,
      "port": 3000,
      "token": "secret",
      "urlCallback": "https://...",
      "retentionDays": 30,
      "cronJob": "0 * * * *",
      "thresholds": { "cpu": 80, "memory": 80 }
    },
    "containers": {
      "refreshRate": 5,
      "services": { "include": [], "exclude": [] }
    }
  }
}
```
