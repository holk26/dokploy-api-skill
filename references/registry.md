# Docker Registry

## Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/registry.create` | POST | `registryName`, `registryType`, `username?`, `password?`, `registryUrl?`, `imagePrefix?`, `organizationId?` | Add registry |
| `/registry.one` | GET | `registryId` | Get registry |
| `/registry.all` | GET | — | List all |
| `/registry.update` | POST | `registryId` + fields | Update |
| `/registry.remove` | POST | `registryId` | Delete |
| `/registry.testRegistry` | POST | `registryId` | Test connection |

## registryType Values

- `dockerhub` — Docker Hub.
- `github` — GitHub Container Registry.
- `gitlab` — GitLab Container Registry.
- `bitbucket` — Bitbucket.
- `gitea` — Gitea.
- `digitalocean` — DigitalOcean Container Registry.
- `custom` — Self-hosted or other.

## Usage

Registries are referenced by `registryId` in:
- `application.saveDockerProvider` (pull images).
- Application builds (push built images).
