# Gitea

Gitea integration provides support for commit statuses, pull request and issue interactions, and labels.

## Overview

Supported actions:
- `commit_status` - Update commit status checks
- `pr_comment` - Post comments on pull requests
- `issue_comment` - Post comments on issues
- `label` - Add/remove labels on PRs/issues

**Note:** Gitea's API is largely compatible with GitHub's API, but with some limitations (no check runs, deployment statuses, or discussions).

## Authentication

### Personal Access Token
Create a personal access token with the following scopes:
1. Go to Settings > Applications > Manage Access Tokens
2. Generate new token with scopes:
   - `repo` - Repository access (read/write)
   - `issue` - Issue and PR comments
   - `write:repository` - For commit statuses (included in `repo`)

### Application OAuth2
For organization-wide deployments:
1. Create OAuth2 application in Settings > Applications
2. Grant permissions: Repository, Issue
3. Use application credentials for token exchange

## Configuration

### Personal Access Token Authentication

```yaml
scm:
  gitea:
    - name: main-instance
      enabled: true
      base_url: "https://gitea.company.example.com"
      insecure_skip_verify: false
      auth:
        secretName: gitea-main-token
        # secretKey: token  # default key name
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
          when: 'event.Resource == "pipelinerun"'
          filter:
            pipelines:
              allow: ["ci-pipeline", "release-pipeline"]

        - name: pr-comment
          type: pr_comment
          enabled: true
          when: 'event.RunName.startsWith("nightly-") && stateIn("success", "failure")'
          template: |
            ## Pipeline {{.State}}
            **Run:** {{.RunName}}
            **Commit:** {{.CommitSHA}}
            {{if .TargetURL}}[View Results]({{.TargetURL}}){{end}}
            {{if eq .State "failure"}}
            :x: Build failed. Check the logs for details.
            {{else if eq .State "success"}}
            :white_check_mark: Build passed successfully!
            {{end}}

        - name: issue-comment
          type: issue_comment
          enabled: true
          when: 'event.Namespace == "production" && stateIn("failure", "error")'
          template: |
            Pipeline {{.Context}} finished: **{{.State}}**
            {{if .TargetURL}}[Results]({{.TargetURL}}){{end}}

        - name: label
          type: label
          enabled: true
          success_label: "ci:passed"
          failure_label: "ci:failed"
```

### OAuth2 Authentication

Gitea supports OAuth2 with the `client_credentials` grant. To set up an OAuth2 application:

1. Go to `/user/settings/applications` on your Gitea instance
2. Create a new OAuth2 application and note the Client ID and Client Secret

```yaml
scm:
  gitea:
    - name: main-instance
      enabled: true
      base_url: "https://gitea.company.example.com"
      auth:
        oauth2:
          clientIDSecretName: gitea-oauth-client
          clientSecretSecretName: gitea-oauth-client
          tokenURL: "https://gitea.company.example.com/login/oauth/access_token"
```

## Action Types

| Action Type | Description | Required Annotations | API Endpoint |
|------------|-------------|---------------------|--------------|
| `commit_status` | Updates commit status checks visible in PR and commit views | `tekton.dev/git-repo`, `tekton.dev/git-commit` | `POST /api/v1/repos/{owner}/{repo}/statuses/{sha}` |
| `pr_comment` | Posts a comment on a pull request | `tekton.dev/git-repo`, `tekton.dev/git-pr` | `POST /api/v1/repos/{owner}/{repo}/issues/{pr}/comments` |
| `issue_comment` | Posts a comment on an issue | `tekton.dev/git-repo`, `tekton.dev/scm-issue` | `POST /api/v1/repos/{owner}/{repo}/issues/{issue}/comments` |
| `label` | Adds or removes labels on PRs or issues | `tekton.dev/git-repo`, `tekton.dev/git-pr` or `tekton.dev/scm-issue` | `POST /api/v1/repos/{owner}/{repo}/issues/{number}/labels` |

## CEL Expression Support

Available fields in `when` expressions:

- `event.Resource` - "pipelinerun" or "taskrun"
- `event.RunName` - Name of the run
- `event.Namespace` - Kubernetes namespace
- `event.State` - "success", "failure", "error", "pending", "running"
- `event.Reason` - Detailed reason for state
- `event.CommitSHA` - Git commit hash
- `event.Repo.Owner` - Repository owner (user or organization)
- `event.Repo.Name` - Repository name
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
- Verify token has `repo` and `issue` scopes
- Check token hasn't been revoked or expired
- Ensure token is from correct Gitea instance
- For organization repositories: verify token owner has access

### 404 Not Found
- Verify repository exists and token has access
- Check repository owner/name format: `owner/repo` (case-sensitive)
- Ensure repository isn't private (or token has private repo access)
- Confirm base URL points to Gitea root (not `/api/v1`)

### Rate Limiting
Gitea rate limiting is configurable per instance:
- Default: Often no rate limit or very high limits
- Administrator can configure in `app.ini`:
  ```ini
  [api]
  ENABLE_SWAGGER = true
  MAX_RESPONSE_ITEMS = 50
  DEFAULT_PAGING_NUM = 30
  ```
- Check response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`
- The relay automatically retries with exponential backoff

### Missing Annotations
Each action type requires specific annotations on PipelineRun/TaskRun:

```yaml
metadata:
  annotations:
    tekton.dev/git-repo: "owner/repo"
    tekton.dev/git-commit: "abc123..."
    tekton.dev/git-pr: "42"  # for PR comments
    tekton.dev/scm-issue: "15"  # for issue comments
```

### Status Not Appearing
- Verify commit SHA is full 40-character hash
- Check repository settings haven't disabled commit statuses
- Ensure base URL is correct (no trailing slash)
- Gitea version must be 1.12+ for full commit status support

### PR Comments vs Issue Comments
Gitea treats PRs as special issues:
- PR number IS the issue number
- Use `pr_comment` type with `tekton.dev/git-pr` annotation
- Use `issue_comment` type with `tekton.dev/scm-issue` annotation
- Both use same underlying API endpoint (`/issues/{number}/comments`)

### Label Color and Description
Gitea labels support color codes:
```yaml
# Labels must exist in repository first
# Create via UI: Issues > Labels > New Label
success_label: "ci:passed"    # Uses existing label color
failure_label: "ci:failed"
```
The relay uses existing labels - it doesn't create new labels automatically.

### Self-Hosted SSL Issues
For self-hosted Gitea with self-signed certificates:
```yaml
insecure_skip_verify: true  # Testing only
```
Production: Add CA certificate to cluster trust store.

### Gitea Version Compatibility

| Feature | Minimum Version | Notes |
|---------|----------------|-------|
| Commit Status | 1.12+ | Earlier versions have limited support |
| OAuth2 Applications | 1.8+ | For app-based authentication |
| Issue/PR Comments | 1.0+ | Core feature, widely supported |
| Labels API | 1.11+ | Full CRUD operations |
| Webhook Validation | 1.12+ | HMAC signature verification |

Check your Gitea version:
```bash
curl https://gitea.company.example.com/api/v1/version
```

### Differences from GitHub

| Feature | GitHub | Gitea |
|---------|--------|-------|
| Check Runs | ✅ Supported | ❌ Not available |
| Deployment Status | ✅ Supported | ❌ Not available |
| Discussions | ✅ Supported | ❌ Not available |
| Commit Status | ✅ Supported | ✅ Supported (1.12+) |
| PR/Issue Comments | ✅ Supported | ✅ Supported |
| Labels | ✅ Supported | ✅ Supported |
| API Compatibility | Native | GitHub-compatible subset |

The relay automatically handles API differences between GitHub and Gitea.
