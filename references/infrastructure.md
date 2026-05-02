# Infrastructure (Servers & Cluster)

## Server Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/server.create` | POST | `name`, `description?`, `ipAddress?`, `port?`, `username?`, `sshKeyId?`, `organizationId?` | Add server |
| `/server.one` | GET | `serverId` | Get server |
| `/server.all` | GET | — | List all |
| `/server.update` | POST | `serverId` + fields | Update |
| `/server.remove` | POST | `serverId` | Delete |
| `/server.setup` | POST | `serverId` | Provision Dokploy agent |
| `/server.getDockerContainers` | GET | `serverId` | List containers |
| `/server.getDockerImages` | GET | `serverId` | List images |
| `/server.getDockerNetworks` | GET | `serverId` | List networks |
| `/server.getDockerVolumes` | GET | `serverId` | List volumes |
| `/server.getSystemInformation` | GET | `serverId` | CPU/RAM/disk info |
| `/server.getResources` | GET | `serverId` | Resource usage |
| `/server.reloadServer` | POST | `serverId` | Reload server agent |
| `/server.stopServer` | POST | `serverId` | Stop agent |
| `/server.startServer` | POST | `serverId` | Start agent |

## Cluster (Swarm) Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/cluster.getNodes` | GET | `serverId?` | List Swarm nodes |
| `/cluster.addWorker` | GET | `serverId?` | Get worker join token/command |
| `/cluster.addManager` | GET | `serverId?` | Get manager join token/command |
| `/cluster.removeWorker` | POST | `nodeId`, `serverId?` | Remove node from Swarm |

## Key Concepts

- **Server**: A Docker host managed by Dokploy. The first server is usually the Dokploy host itself.
- **Cluster**: Docker Swarm mode. The first server initializes the Swarm as manager.
- Additional servers can join as workers or managers using the token from `addWorker`/`addManager`.
