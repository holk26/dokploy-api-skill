# Auth, Users & Organizations

## User Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/user.create` | POST | `email`, `password`, `name?`, `organizationId?` | Create user |
| `/user.one` | GET | `userId` | Get user |
| `/user.all` | GET | — | List users |
| `/user.update` | POST | `userId` + fields | Update |
| `/user.remove` | POST | `userId` | Delete |
| `/user.changePassword` | POST | `userId`, `currentPassword`, `newPassword` | Change password |
| `/user.generateToken` | POST | — | Generate API token |

## Organization Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/organization.create` | POST | `name`, `description?` | Create org |
| `/organization.one` | GET | `organizationId` | Get org |
| `/organization.all` | GET | — | List orgs |
| `/organization.update` | POST | `organizationId` + fields | Update |
| `/organization.remove` | POST | `organizationId` | Delete |

## Custom Role Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/customRole.create` | POST | `name`, `description?`, `permissions[]`, `organizationId?` | Create role |
| `/customRole.one` | GET | `customRoleId` | Get role |
| `/customRole.all` | GET | — | List roles |
| `/customRole.update` | POST | `customRoleId` + fields | Update |
| `/customRole.remove` | POST | `customRoleId` | Delete |

## SSO Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/sso.create` | POST | `name`, `provider`, `clientId`, `clientSecret`, `redirectUri`, `organizationId?` | Add SSO provider |
| `/sso.one` | GET | `ssoId` | Get SSO config |
| `/sso.all` | GET | — | List SSO configs |
| `/sso.update` | POST | `ssoId` + fields | Update |
| `/sso.remove` | POST | `ssoId` | Delete |

## Authentication

All API requests require an `x-api-key` header with a valid token:
```
x-api-key: <token>
```

Obtain token via:
- `POST /user.generateToken` (for service accounts).
- Web UI → Profile → API Tokens.
