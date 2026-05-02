# Domains & Certificates

## Domain Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/domain.create` | POST | `host`, `port`, `serviceType`, `serviceId`, `path?`, `https?`, `certificateType?`, `customCertResolver?` | Create domain |
| `/domain.one` | GET | `domainId` | Get domain |
| `/domain.all` | GET | — | List all |
| `/domain.update` | POST | `domainId` + fields | Update |
| `/domain.remove` | POST | `domainId` | Delete |
| `/domain.assignCertificate` | POST | `domainId`, `certificateId` | Assign custom cert |

### serviceType Values

`application`, `compose`, `mysql`, `postgres`, `redis`, `mongo`, `mariadb`, `libsql`

### certificateType Values

- `letsencrypt` — Auto-provisioned (default).
- `none` — No TLS.
- `custom` — Use uploaded certificate.

## Certificate Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/certificates.create` | POST | `name`, `certificateData`, `privateKey`, `organizationId`, `serverId?`, `autoRenew?` | Upload cert |
| `/certificates.one` | GET | `certificateId` | Get cert |
| `/certificates.all` | GET | — | List all |
| `/certificates.update` | POST | `certificateId`, `name?`, `certificateData?`, `privateKey?` | Update |
| `/certificates.remove` | POST | `certificateId` | Delete |

## Key Fields

- **Domain**: `domainId`, `host`, `port`, `path`, `https`, `certificateType`, `serviceType`, `serviceId`
- **Certificate**: `certificateId`, `name`, `certificateData` (PEM), `privateKey` (PEM), `autoRenew`, `organizationId`

## Typical Flow

1. App/database/compose is running on a configured server.
2. Create domain pointing to it: `POST /domain.create` with `host=app.example.com`, `port=3000`, `serviceType=application`, `serviceId=<appId>`.
3. Dokploy **automatically generates Traefik routing rules** — no manual labels needed.
4. If `certificateType=letsencrypt`, Dokploy auto-requests via Let's Encrypt.
5. If custom cert needed: upload via `certificates.create`, then `domain.assignCertificate`.

## Important Notes

- **Do NOT add Traefik labels manually** to docker-compose.yml or Dockerfile. Dokploy generates `traefik.http.routers.*`, `traefik.http.services.*` labels automatically from domain configuration.
- The service must have `ports` exposed in docker-compose.yml for Dokploy to route traffic.
- Domains without a valid server assignment will not route traffic even if status shows `running`.
