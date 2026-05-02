# Applications

## Lifecycle Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/application.create` | POST | `name`, `appName`, `environmentId`, `description?`, `serverId?` | Create app |
| `/application.one` | GET | `applicationId` | Get app details |
| `/application.update` | POST | `applicationId` + fields | Update app |
| `/application.delete` | POST | `applicationId` | Delete app |
| `/application.start` | POST | `applicationId` | Start containers |
| `/application.stop` | POST | `applicationId` | Stop containers |
| `/application.deploy` | POST | `applicationId`, `title?`, `description?` | Deploy |
| `/application.redeploy` | POST | `applicationId`, `title?`, `description?` | Redeploy |
| `/application.cancelDeployment` | POST | `applicationId` | Cancel active deploy |
| `/application.killBuild` | POST | `applicationId` | Kill build process |
| `/application.cleanQueues` | POST | `applicationId` | Clear job queues |
| `/application.clearDeployments` | POST | `applicationId` | Clear deployment history |
| `/application.markRunning` | POST | `applicationId` | Force mark as running |
| `/application.move` | POST | `applicationId`, `targetEnvironmentId` | Move to other env |
| `/application.search` | GET | `q?`, `name?`, `appName?`, `projectId?`, `environmentId?`, `limit?`, `offset?` | Search apps |

## Configuration Endpoints

| Endpoint | Method | Key Params | Description |
|----------|--------|------------|-------------|
| `/application.saveEnvironment` | POST | `applicationId`, `env?`, `buildArgs?`, `buildSecrets?`, `createEnvFile` | Set env vars |
| `/application.saveBuildType` | POST | `applicationId`, `buildType`, `dockerfile?`, `dockerContextPath?`, `publishDirectory?` | Set builder |
| `/application.saveGithubProvider` | POST | `applicationId`, `repository`, `branch`, `owner`, `githubId`, `triggerType?` | Link GitHub |
| `/application.saveGitlabProvider` | POST | `applicationId`, `gitlabRepository`, `gitlabBranch`, `gitlabOwner`, `gitlabId` | Link GitLab |
| `/application.saveBitbucketProvider` | POST | `...` | Link Bitbucket |
| `/application.saveGiteaProvider` | POST | `...` | Link Gitea |
| `/application.saveDockerProvider` | POST | `applicationId`, `dockerImage`, `username?`, `password?`, `registryUrl?` | Link Docker image |
| `/application.saveGitProvider` | POST | `applicationId`, `customGitUrl`, `customGitBranch`, `customGitSSHKeyId?` | Link generic Git |
| `/application.disconnectGitProvider` | POST | `applicationId` | Unlink Git |
| `/application.updateTraefikConfig` | POST | `applicationId`, `traefikConfig` | Custom Traefik rules |
| `/application.readTraefikConfig` | GET | `applicationId` | Read Traefik config |
| `/application.refreshToken` | POST | `applicationId` | Refresh webhook token |

## Logs & Monitoring

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/application.readLogs` | GET | `applicationId`, `tail?` (default 100), `since?` (`all` or `\d+[smhd]`), `search?` | Container logs |
| `/application.readAppMonitoring` | GET | `appName` | Monitoring metrics |

## File Upload

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/application.dropDeployment` | POST (multipart) | `applicationId`, `zip` (file), `dropBuildPath?` | Upload ZIP |

## Build Types

- `dockerfile` — `dockerfile?`, `dockerContextPath?`, `dockerBuildStage?`
- `nixpacks`
- `railpack` — `railpackVersion?`
- `heroku_buildpacks` — `herokuVersion?`
- `paketo_buildpacks`
- `static` — `publishDirectory` (required), `isStaticSpa?`

## Source Types

`github`, `gitlab`, `bitbucket`, `gitea`, `git`, `docker`, `drop`
