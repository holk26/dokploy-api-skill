# Security & Audit

## Security Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/security.create` | POST | `name`, `username?`, `password?`, `serviceType`, `serviceId` | Add HTTP Basic Auth |
| `/security.one` | GET | `securityId` | Get security config |
| `/security.all` | GET | — | List all |
| `/security.update` | POST | `securityId` + fields | Update |
| `/security.remove` | POST | `securityId` | Delete |

## Audit Log Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/auditLog.all` | GET | `limit?`, `offset?`, `userId?`, `organizationId?` | List audit logs |
| `/auditLog.one` | GET | `auditLogId` | Get log entry |

## Notes

- `security` adds HTTP Basic Auth in front of a service (via Traefik middleware).
- `auditLog` tracks admin actions for compliance.
