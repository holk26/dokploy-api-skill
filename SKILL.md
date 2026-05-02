---
name: dokploy-api
description: Interact with Dokploy deployment platform via its REST API. Use when the user needs to deploy applications, manage services (databases, compose stacks), configure domains/certificates, handle Git providers, manage projects/environments, or perform any Dokploy administrative task through the API. Covers application lifecycle, database management (MySQL, Postgres, Redis, Mongo, MariaDB, LibSQL), Docker Compose/Stack deployments, backups, domains, certificates, registry, cluster management, and server operations.
---

# Dokploy API Skill

## Overview

Dokploy is a deployment platform (PaaS) for managing applications, databases, and Docker Compose/Stack services. The API is tRPC-based but exposed as REST via OpenAPI at `/api`.

**Base URL**: `https://<dokploy-host>/api`  
**Auth**: `x-api-key: <token>` header required for all endpoints. (Note: NOT `Authorization` — Dokploy uses a custom `x-api-key` header.)  
**Version**: v0.29.2

## Core Concepts

- **Project**: Top-level container for environments and services.
- **Environment**: Subdivision of a project (e.g., prod, staging).
- **Application**: Deployable service from Git, Docker image, or file drop.
- **Compose**: Docker Compose or Docker Stack deployment.
- **Database Services**: MySQL, Postgres, Redis, Mongo, MariaDB, LibSQL.
- **Server**: Physical or virtual server where services run.
- **Domain + Certificate**: HTTPS routing and TLS termination.
- **Registry**: Docker registry for image pulls.
- **Backup**: Scheduled or manual backups to S3-compatible destinations.

## Workflow Patterns

### 1. Deploy an Application from GitHub

1. Ensure GitHub provider is configured (`github.githubProviders` + `github.create`).
2. Create application: `POST /application.create` with `name`, `appName`, `environmentId`.
3. Configure GitHub source: `POST /application.saveGithubProvider` with `repository`, `branch`, `owner`, `githubId`.
4. Set build type: `POST /application.saveBuildType` (`dockerfile`, `nixpacks`, `railpack`, `static`, etc.).
5. Add environment variables: `POST /application.saveEnvironment`.
6. Deploy: `POST /application.deploy` or `POST /application.redeploy`.
7. Add domain: `POST /domain.create` linked to the application.

### 2. Deploy a Database

1. Choose database type (mysql, postgres, redis, mongo, mariadb, libsql).
2. Create: `POST /<type>.create` with `name`, `appName`, `environmentId`.
3. Start: `POST /<type>.start`.
4. (Optional) Add domain for external access: `POST /domain.create`.
5. (Optional) Configure backups: `POST /backup.create`.

### 3. Deploy Docker Compose

1. Create compose project: `POST /compose.create` with `name`, `environmentId`, `composeType` (`docker-compose` or `stack`).
2. Configure source (Git or raw compose file).
3. Deploy: `POST /compose.deploy`.

### 4. Add HTTPS Domain to Service

1. Create domain: `POST /domain.create` with `host`, `port`, `serviceType` (`application`, `compose`, `mysql`, etc.), `serviceId`.
2. Certificate is auto-provisioned via Let's Encrypt, or upload custom: `POST /certificates.create`.

**Important**: Dokploy automatically generates Traefik labels for routing. **Do NOT add manual Traefik labels** to your `docker-compose.yml` — Dokploy handles this internally based on configured domains.

## API Organization

Endpoints are grouped by tag. See reference files for full endpoint listings per domain:

| Tag | Purpose | Reference |
|-----|---------|-----------|
| `project` | Projects and environments | [projects.md](references/projects.md) |
| `application` | App lifecycle, builds, env vars | [applications.md](references/applications.md) |
| `compose` | Docker Compose/Stack | [compose.md](references/compose.md) |
| `mysql`, `postgres`, `redis`, `mongo`, `mariadb`, `libsql` | Databases | [databases.md](references/databases.md) |
| `domain` | Domains and routing | [domains.md](references/domains.md) |
| `certificates` | TLS certificates | [domains.md](references/domains.md) |
| `backup` | Scheduled and manual backups | [backups.md](references/backups.md) |
| `registry` | Docker registries | [registry.md](references/registry.md) |
| `server`, `cluster` | Server and Swarm cluster mgmt | [infrastructure.md](references/infrastructure.md) |
| `github`, `gitlab`, `bitbucket`, `gitea`, `gitProvider` | Git integrations | [git-providers.md](references/git-providers.md) |
| `deployment` | Deployment records | [deployments.md](references/deployments.md) |
| `user`, `organization`, `customRole`, `sso` | Auth and RBAC | [auth.md](references/auth.md) |
| `settings`, `admin` | Server settings and monitoring | [settings.md](references/settings.md) |
| `mounts`, `port`, `redirects`, `destination` | Storage, ports, redirects, S3 | [resources.md](references/resources.md) |
| `security`, `auditLog` | Security and audit | [security.md](references/security.md) |

## Common Request/Response Patterns

- **Create**: `POST /<resource>.create` → returns created object.
- **Read one**: `GET /<resource>.one?<idParam>=<id>`.
- **Read all**: `GET /<resource>.all` (most resources).
- **Update**: `POST /<resource>.update` with ID + fields.
- **Delete**: `POST /<resource>.remove` or `POST /<resource>.delete`.
- **Actions**: `POST /<resource>.<action>` (e.g., `start`, `stop`, `deploy`, `redeploy`).

### Build Types for Applications

- `dockerfile` — Uses Dockerfile in repo.
- `nixpacks` — Auto-detects with Nixpacks.
- `railpack` — Uses Railpack builder.
- `heroku_buildpacks` — Heroku-style buildpacks.
- `paketo_buildpacks` — Cloud Native Buildpacks.
- `static` — Static site (requires `publishDirectory`).

### Source Types for Applications

- `github`, `gitlab`, `bitbucket`, `gitea` — Git providers.
- `git` — Generic Git with SSH key.
- `docker` — Docker image from registry.
- `drop` — Upload ZIP file directly.

## Error Codes

Standard HTTP + tRPC error wrapper:
- `400` — `error.BAD_REQUEST`
- `401` — `error.UNAUTHORIZED` (missing/invalid token)
- `403` — `error.FORBIDDEN` (insufficient permissions)
- `404` — `error.NOT_FOUND`
- `500` — `error.INTERNAL_SERVER_ERROR`

## Tips

- `appName` must match `^[a-zA-Z0-9._-]+$`, max 63 chars. Used as Docker service name.
- When creating a resource, `environmentId` is required to place it in the correct project environment.
- **`serverId` is REQUIRED for deployment**. A compose/app without a server will show status changes but containers won't actually run. The server must be configured in Dokploy first.
- **Do NOT add Traefik labels manually** — Dokploy generates them automatically from configured domains.
- For GitHub/GitLab integrations, the `gitProvider` must be configured first before linking to applications.
- Backups require a `destination` (S3-compatible) configured first.
- Use `application.readLogs` and `compose.readLogs` to stream container logs.
- Preview deployments are supported for Git-based applications with `isPreviewDeploymentsActive`.
