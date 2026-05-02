# Deployments

## Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/deployment.all` | GET | `applicationId?`, `composeId?`, `serverId?`, `limit?`, `offset?` | List deployments |
| `/deployment.one` | GET | `deploymentId` | Get deployment |
| `/deployment.remove` | POST | `deploymentId` | Delete deployment record |
| `/deployment.stop` | POST | `deploymentId` | Stop running deployment |

## Key Fields

- `deploymentId`: Unique deployment identifier.
- `status`: `running`, `success`, `error`, `cancelled`.
- `title`, `description`: User-provided deploy metadata.
- `createdAt`, `finishedAt`: Timestamps.
- `logPath`: Path to build logs.

## Notes

- Deployments are created automatically by `application.deploy` or `compose.deploy`.
- Use `application.readLogs` or `compose.readLogs` for real-time log streaming.
- `application.clearDeployments` removes all history for an app.
