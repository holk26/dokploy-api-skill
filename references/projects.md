# Projects & Environments

## Project Endpoints

| Endpoint | Method | Params (body/query) | Description |
|----------|--------|---------------------|-------------|
| `/project.create` | POST | `name`, `description?` | Create project |
| `/project.one` | GET | `projectId` | Get project details |
| `/project.all` | GET | — | List all projects |
| `/project.update` | POST | `projectId`, `name`, `description?` | Update project |
| `/project.remove` | POST | `projectId` | Delete project |

## Environment Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/environment.create` | POST | `name`, `projectId`, `description?` | Create environment |
| `/environment.one` | GET | `environmentId` | Get environment |
| `/environment.all` | GET | — | List environments |
| `/environment.update` | POST | `environmentId`, `name`, `description?` | Update |
| `/environment.remove` | POST | `environmentId` | Delete |

## Key Fields

- **Project**: `projectId`, `name`, `description`, `createdAt`
- **Environment**: `environmentId`, `name`, `description`, `projectId`, `createdAt`

## Typical Flow

1. Create project → get `projectId`.
2. Create environments within project (e.g., `production`, `staging`).
3. Create apps/databases/compose in a specific `environmentId`.
