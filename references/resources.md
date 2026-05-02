# Resources (Mounts, Ports, Redirects, Destinations)

## Mounts (Volumes)

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/mounts.create` | POST | `type`, `hostPath?`, `mountPath`, `volumeName?`, `serviceType`, `serviceId`, `filePath?`, `content?` | Create mount |
| `/mounts.one` | GET | `mountId` | Get mount |
| `/mounts.all` | GET | — | List all |
| `/mounts.update` | POST | `mountId` + fields | Update |
| `/mounts.remove` | POST | `mountId` | Delete |

### mountType Values

- `bind` — Bind mount (`hostPath` → `mountPath`).
- `volume` — Named Docker volume (`volumeName` → `mountPath`).
- `file` — Inline file mount (`filePath`, `content`).

### serviceType Values

`application`, `compose`, `mysql`, `postgres`, `redis`, `mongo`, `mariadb`, `libsql`

## Ports

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/port.create` | POST | `publishedPort`, `targetPort`, `protocol?` (`tcp`\|`udp`), `serviceType`, `serviceId` | Expose port |
| `/port.one` | GET | `portId` | Get port |
| `/port.all` | GET | — | List all |
| `/port.update` | POST | `portId` + fields | Update |
| `/port.remove` | POST | `portId` | Delete |

## Redirects

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/redirects.create` | POST | `regex`, `replacement`, `permanent?`, `serviceType`, `serviceId` | Create redirect |
| `/redirects.one` | GET | `redirectId` | Get redirect |
| `/redirects.all` | GET | — | List all |
| `/redirects.update` | POST | `redirectId` + fields | Update |
| `/redirects.remove` | POST | `redirectId` | Delete |

## Destinations (S3 for Backups)

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/destination.create` | POST | `name`, `accessKey`, `secretKey`, `bucket`, `region`, `endpoint?`, `provider?` | Add S3 destination |
| `/destination.one` | GET | `destinationId` | Get destination |
| `/destination.all` | GET | — | List all |
| `/destination.update` | POST | `destinationId` + fields | Update |
| `/destination.remove` | POST | `destinationId` | Delete |
| `/destination.testConnection` | POST | `destinationId` | Test S3 connection |
