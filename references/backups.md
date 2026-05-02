# Backups

## Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/backup.create` | POST | `schedule`, `prefix`, `destinationId`, `database`, `databaseType`, `backupType` (`database`\|`compose`), `enabled?`, `keepLatestCount?`, `serviceName?`, `metadata?`, `mariadbId?`, `mysqlId?`, `postgresId?`, `mongoId?`, `libsqlId?`, `composeId?` | Create backup schedule |
| `/backup.one` | GET | `backupId` | Get backup |
| `/backup.update` | POST | `backupId` + fields | Update schedule |
| `/backup.remove` | POST | `backupId` | Delete schedule |
| `/backup.manualBackupPostgres` | POST | `backupId` | Run Postgres backup now |
| `/backup.manualBackupMySql` | POST | `backupId` | Run MySQL backup now |
| `/backup.manualBackupMariadb` | POST | `backupId` | Run MariaDB backup now |
| `/backup.manualBackupMongo` | POST | `backupId` | Run Mongo backup now |
| `/backup.manualBackupLibsql` | POST | `backupId` | Run LibSQL backup now |
| `/backup.manualBackupCompose` | POST | `backupId` | Run Compose backup now |
| `/backup.manualBackupWebServer` | POST | `backupId` | Run web server backup now |
| `/backup.listBackupFiles` | GET | `destinationId`, `search`, `serverId?` | List backup files in destination |

## Key Fields

- `schedule`: Cron expression (e.g., `0 2 * * *` for daily 2 AM).
- `prefix`: Filename prefix for backup archives.
- `destinationId`: S3-compatible destination (see `destination` endpoints).
- `databaseType`: `postgres`, `mariadb`, `mysql`, `mongo`, `web-server`, `libsql`.
- `backupType`: `database` or `compose`.
- `keepLatestCount`: Retention policy (keep N latest backups).

## Prerequisites

A `destination` must exist first:
- `POST /destination.create` with S3 credentials (`accessKey`, `secretKey`, `bucket`, `region`, `endpoint`).
