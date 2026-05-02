# Databases

Supported types: `mysql`, `postgres`, `redis`, `mongo`, `mariadb`, `libsql`.

All database types share the same endpoint pattern (replace `<type>`):

## Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/<type>.create` | POST | `name`, `appName`, `environmentId`, `description?`, `serverId?`, `databaseUser?`, `databasePassword?` | Create |
| `/<type>.one` | GET | `<type>Id` | Get details |
| `/<type>.all` | GET | — | List all |
| `/<type>.update` | POST | `<type>Id` + fields | Update |
| `/<type>.remove` | POST | `<type>Id` | Delete |
| `/<type>.start` | POST | `<type>Id` | Start container |
| `/<type>.stop` | POST | `<type>Id` | Stop container |
| `/<type>.deploy` | POST | `<type>Id` | Deploy/redeploy |
| `/<type>.saveEnvironment` | POST | `<type>Id`, `env?` | Set env vars |
| `/<type>.readLogs` | GET | `<type>Id`, `tail?`, `since?`, `search?` | Logs |

## Type-Specific Notes

### Postgres
- Default superuser: `postgres`.
- Supports extensions and custom configs.

### MySQL / MariaDB
- Default root password set via `databasePassword`.
- MariaDB is a drop-in MySQL replacement.

### Redis
- No auth by default unless `requirepass` is set via env.

### Mongo
- Default auth database: `admin`.

### LibSQL (Turso/SQLite)
- Edge-compatible SQLite.
- Supports replication and embedded replicas.

## Common Fields

- `databaseUser`: Initial admin user.
- `databasePassword`: Initial password.
- `databaseName`: Default database name (varies by type).
- `command`, `args`: Override container startup.
- `volumes`: Persistent storage mounts.
