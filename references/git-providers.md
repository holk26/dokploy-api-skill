# Git Providers

## Git Provider (Generic) Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/gitProvider.create` | POST | `name`, `providerType`, `organizationId?` | Create provider config |
| `/gitProvider.one` | GET | `gitProviderId` | Get provider |
| `/gitProvider.all` | GET | — | List all |
| `/gitProvider.update` | POST | `gitProviderId` + fields | Update |
| `/gitProvider.remove` | POST | `gitProviderId` | Delete |

## GitHub Endpoints

| Endpoint | Method | Params | Description |
|----------|--------|--------|-------------|
| `/github.create` | POST | `authId`, `name`, `githubId?`, `githubUsername?`, `githubEmail?`, `githubAvatarUrl?`, `gitProviderId?`, `organizationId?` | Link GitHub account |
| `/github.one` | GET | `githubId` | Get GitHub account |
| `/github.githubProviders` | GET | — | List linked GitHub accounts |
| `/github.getGithubRepositories` | GET | `githubId` | List repos |
| `/github.getGithubBranches` | GET | `owner`, `repo`, `githubId?` | List branches |
| `/github.testConnection` | POST | `githubId` | Test token validity |
| `/github.update` | POST | `githubId`, `gitProviderId`, `name` | Update |
| `/github.remove` | POST | `githubId` | Unlink |

## GitLab Endpoints

Same pattern as GitHub: `gitlab.create`, `gitlab.one`, `gitlab.gitlabProviders`, `gitlab.getGitlabRepositories`, `gitlab.getGitlabBranches`, `gitlab.testConnection`, `gitlab.update`, `gitlab.remove`.

## Bitbucket Endpoints

Same pattern: `bitbucket.create`, `bitbucket.one`, `bitbucket.bitbucketProviders`, `bitbucket.getBitbucketRepositories`, `bitbucket.getBitbucketBranches`, `bitbucket.testConnection`, `bitbucket.update`, `bitbucket.remove`.

## Gitea Endpoints

Same pattern: `gitea.create`, `gitea.one`, `gitea.giteaProviders`, `gitea.getGiteaRepositories`, `gitea.getGiteaBranches`, `gitea.testConnection`, `gitea.update`, `gitea.remove`.

## Typical Flow

1. Create `gitProvider` with `providerType` (`github`, `gitlab`, `bitbucket`, `gitea`).
2. Link account: `github.create` with OAuth `authId` or personal access token.
3. Use `githubId` when configuring app source: `application.saveGithubProvider`.
