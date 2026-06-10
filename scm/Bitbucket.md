# Bitbucket

Bitbucket integration supports both Cloud and Server/Data Center deployments with commit statuses and pull request comments.

## Overview

Supported actions:
- `commit_status` - Update commit build status
- `pr_comment` - Post comments on pull requests

**Note:** Bitbucket has more limited action support compared to GitHub/GitLab. Issue comments, labels, and check runs are not available through the standard API.

## Authentication

### Bitbucket Cloud
Uses username + app password:
1. Go to Personal Settings > App passwords
2. Create app password with permissions:
   - Repositories: Read, Write
   - Pull requests: Read, Write

**Note:** Bitbucket Cloud Access Tokens (those with an `ATATT3x` prefix) can use `x-token-auth` as the username with the token as the app password.

### Bitbucket Cloud OAuth2 Consumer
For workspace-wide deployments using OAuth2:
1. Go to Workspace Settings > OAuth consumers > Add consumer
2. Grant permissions: Repositories (Read, Write), Pull requests (Read, Write)
3. Use `client_credentials` grant with the consumer key and secret

### Bitbucket Server/Data Center
Uses Personal Access Token:
1. Go to Profile > Manage account > Personal access tokens
2. Create token with permissions:
   - Project: Read
   - Repository: Write

## Configuration

### Bitbucket Cloud (App Password)

```yaml
scm:
  bitbucket:
    - name: cloud-instance
      variant: cloud
      enabled: true
      base_url: "https://api.bitbucket.org/2.0"
      insecure_skip_verify: false
      auth:
        username_file: "/etc/secrets/bitbucket/cloud-instance/username"
        app_password_file: "/etc/secrets/bitbucket/cloud-instance/app_password"
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
          when: 'event.Resource == "pipelinerun"'

        - name: pr-comment
          type: pr_comment
          enabled: true
          when: 'stateIn("success", "failure")'
          template: |
            ## Pipeline {{.State}}
            **Run:** {{.RunName}}
            **Commit:** {{.CommitSHA}}
            {{if .TargetURL}}[View Results]({{.TargetURL}}){{end}}
```

### Bitbucket Cloud (OAuth2 Consumer)

```yaml
scm:
  bitbucket:
    - name: cloud-instance
      variant: cloud
      enabled: true
      base_url: "https://api.bitbucket.org/2.0"
      auth:
        oauth2:
          client_id_file: "/etc/secrets/bitbucket/cloud-instance/client_id"
          client_secret_file: "/etc/secrets/bitbucket/cloud-instance/client_secret"
          token_url: "https://bitbucket.org/site/oauth2/access_token"
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
```

### Bitbucket Server/Data Center

```yaml
scm:
  bitbucket:
    - name: server-instance
      variant: server
      enabled: true
      base_url: "https://bitbucket.company.example.com"
      insecure_skip_verify: false
      auth:
        token_file: "/etc/secrets/bitbucket/server-instance/token"
        # token_key: token  # optional, default: token
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
          when: 'event.Resource == "pipelinerun"'

        - name: pr-comment
          type: pr_comment
          enabled: true
          when: 'event.State == "failure"'
          template: |
            ## Pipeline Failed
            **Run:** {{.RunName}}
            {{if .TargetURL}}[View Details]({{.TargetURL}}){{end}}
```

## Action Types

| Action Type | Description | Required Annotations | API Endpoint |
|------------|-------------|---------------------|--------------|
| `commit_status` | Updates commit build status visible in PR and commit views | `tekton.dev/git-repo`, `tekton.dev/git-commit` | **Cloud:** `POST /repositories/{workspace}/{repo}/commit/{sha}/statuses/build`<br>**Server:** `POST /rest/build-status/1.0/commits/{sha}` |
| `pr_comment` | Posts a comment on a pull request | `tekton.dev/git-repo`, `tekton.dev/git-pr` | **Cloud:** `POST /repositories/{workspace}/{repo}/pullrequests/{pr}/comments`<br>**Server:** `POST /rest/api/1.0/projects/{project}/repos/{repo}/pull-requests/{pr}/comments` |

## CEL Expression Support

Available fields in `when` expressions:

- `event.Resource` - "pipelinerun" or "taskrun"
- `event.RunName` - Name of the run
- `event.Namespace` - Kubernetes namespace
- `event.State` - "success", "failure", "error", "pending", "running"
- `event.Reason` - Detailed reason for state
- `event.CommitSHA` - Git commit hash
- `event.Repo.Owner` - Workspace (Cloud) or Project key (Server)
- `event.Repo.Name` - Repository slug
- `event.IsFinally` - Boolean indicating if TaskRun is in finally block

Helper functions:
- `stateIn("success", "failure")` - Check if state matches any value
- `event.RunName.startsWith("prefix")` - String prefix check
- `event.RunName.contains("substring")` - String contains check

## Template Variables

Available in `template` fields:

- `{{.State}}` - Current state (success, failure, etc.)
- `{{.RunName}}` - Pipeline/Task run name
- `{{.CommitSHA}}` - Git commit SHA
- `{{.TargetURL}}` - Link to Tekton Dashboard or logs
- `{{.Context}}` - Status context identifier
- `{{.Description}}` - Status description

## Troubleshooting

### 401 Unauthorized

**Cloud:**
- Verify username is correct (not email)
- Check app password hasn't been revoked
- Ensure app password has both Repository and Pull Request permissions

**Server:**
- Verify personal access token is valid
- Check token has Repository Write permission
- Ensure token hasn't expired

### 404 Not Found

**Cloud:**
- Verify workspace and repository slug are correct
- Check repository format: `workspace/repo-slug` (not `workspace/Repo Name`)
- Workspace is different from username (find in repository URL)

**Server:**
- Verify project key (uppercase, e.g., `PROJ`) and repository slug
- Check base URL doesn't include `/rest/api/` suffix (added automatically)
- Ensure repository exists and token has access

### Rate Limiting

**Cloud:**
- Standard tier: 1,000 requests/hour
- Premium: Higher limits (varies by plan)
- Check `X-RateLimit-Remaining` header

**Server:**
- Configurable by administrator
- Default limits vary by deployment
- The relay automatically retries with exponential backoff

### Missing Annotations
Each action type requires specific annotations on PipelineRun/TaskRun:

```yaml
metadata:
  annotations:
    tekton.dev/git-repo: "workspace/repo"  # Cloud
    # OR
    tekton.dev/git-repo: "PROJ/repo"  # Server (project key)
    tekton.dev/git-commit: "abc123..."
    tekton.dev/git-pr: "42"  # for PR comments
```

### Cloud vs Server Differences

| Feature | Cloud | Server/Data Center |
|---------|-------|-------------------|
| Authentication | Username + App Password | Personal Access Token |
| API Version | 2.0 REST API | 1.0 REST API |
| Base URL | `https://api.bitbucket.org/2.0` | `https://bitbucket.company.example.com` |
| Repository ID | `workspace/repo-slug` | `PROJECT-KEY/repo-slug` |
| Workspace | Required (organization name) | Not used |
| Project Key | Not used | Required (uppercase) |

### Build Status Not Appearing

**Cloud:**
- Verify commit SHA is full 40-character hash (not abbreviated)
- Check repository has Pipelines enabled (Settings > Pipelines)

**Server:**
- Ensure Build Status plugin is installed (bundled by default)
- Verify commit exists in repository
- Check token has Project Read + Repository Write permissions

### PR Comments Truncated
Bitbucket has comment length limits:
- Cloud: 32,768 characters
- Server: Varies by version (typically 32KB-64KB)
- Keep templates concise to avoid truncation
