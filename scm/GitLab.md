# GitLab

GitLab integration supports commit statuses, merge request interactions, issue management, and labels.

## Overview

Supported actions:
- `commit_status` - Update commit pipeline status
- `pr_comment` - Post comments on merge requests (MR notes)
- `issue_comment` - Post comments on issues
- `label` - Add/remove labels on MRs/issues

## Authentication

### Personal Access Token (PAT)
Create a personal access token with the following scopes:
- `api` - Full API access (recommended for all operations)
- OR `write_repository` - For commit statuses and repository operations

### Project/Group Access Token
For project-scoped or group-scoped deployments:
- Create under Settings > Access Tokens
- Select role: Developer or higher
- Scopes: `api` or `write_repository`

## Configuration

### Personal Access Token (PAT) Authentication

```yaml
scm:
  gitlab:
    - name: cloud-instance
      enabled: true
      base_url: "https://gitlab.com/api/v4"
      insecure_skip_verify: false
      auth:
        secretName: gitlab-cloud-token
        # secretKey: token  # default key name
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
          when: 'event.Resource == "pipelinerun"'

        - name: mr-comment
          type: pr_comment
          enabled: true
          when: 'event.Resource == "pipelinerun" && stateIn("failure", "error")'
          template: |
            ## Pipeline {{.State}}
            **Run:** {{.RunName}}
            **Commit:** {{.CommitSHA}}
            {{if .TargetURL}}[View Results]({{.TargetURL}}){{end}}
            {{if eq .State "failure"}}
            :x: Build failed. Check the logs for details.
            {{end}}

        - name: issue-comment
          type: issue_comment
          enabled: true
          when: 'event.Namespace == "production" && stateIn("failure", "error")'
          template: |
            Pipeline {{.Context}} finished with state: **{{.State}}**
            {{if .TargetURL}}[View Results]({{.TargetURL}}){{end}}

        - name: label
          type: label
          enabled: true
          success_label: "pipeline::success"
          failure_label: "pipeline::failed"

    - name: self-hosted
      enabled: true
      base_url: "https://gitlab.company.example.com/api/v4"
      insecure_skip_verify: false
      auth:
        secretName: gitlab-server-token
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
```

### OAuth2 Authentication

GitLab supports OAuth2 with the `client_credentials` grant. To set up an OAuth2 application:

1. Go to GitLab Settings > Applications
2. Create a new application with scopes: `api` (or `write_repository`)
3. Note the Client ID and Client Secret

```yaml
scm:
  gitlab:
    - name: cloud-instance
      enabled: true
      base_url: "https://gitlab.com/api/v4"
      auth:
        oauth2:
          clientIDSecretName: gitlab-oauth-client
          clientSecretSecretName: gitlab-oauth-client
          tokenURL: "https://gitlab.com/oauth/token"
```

For self-hosted GitLab, replace the `tokenURL` with your instance URL:

```yaml
      auth:
        oauth2:
          clientIDSecretName: gitlab-oauth-client
          clientSecretSecretName: gitlab-oauth-client
          tokenURL: "https://gitlab.company.example.com/oauth/token"
```

## Action Types

| Action Type | Description | Required Annotations | API Endpoint |
|------------|-------------|---------------------|--------------|
| `commit_status` | Updates commit pipeline status visible in MR and commit views | `tekton.dev/git-repo`, `tekton.dev/git-commit` | `POST /projects/{id}/statuses/{sha}` |
| `pr_comment` | Posts a note on a merge request | `tekton.dev/git-repo`, `tekton.dev/git-pr` | `POST /projects/{id}/merge_requests/{mr}/notes` |
| `issue_comment` | Posts a comment on an issue | `tekton.dev/git-repo`, `tekton.dev/scm-issue` | `POST /projects/{id}/issues/{issue}/notes` |
| `label` | Adds or removes labels on MRs or issues | `tekton.dev/git-repo`, `tekton.dev/git-pr` or `tekton.dev/scm-issue` | `PUT /projects/{id}/merge_requests/{mr}` or `PUT /projects/{id}/issues/{issue}` |

## CEL Expression Support

Available fields in `when` expressions:

- `event.Resource` - "pipelinerun" or "taskrun"
- `event.RunName` - Name of the run
- `event.Namespace` - Kubernetes namespace
- `event.State` - "success", "failure", "error", "pending", "running"
- `event.Reason` - Detailed reason for state
- `event.CommitSHA` - Git commit hash
- `event.Repo.Owner` - Project namespace/group
- `event.Repo.Name` - Project name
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
- Verify token has `api` or `write_repository` scope
- Check token hasn't been revoked
- Ensure token is from correct GitLab instance (Cloud vs self-hosted)
- For project/group tokens: verify not expired

### 404 Not Found
- Verify project exists and token has access
- Check project path format: `namespace/project` (URL-encoded: `namespace%2Fproject`)
- For self-hosted: confirm `base_url` includes `/api/v4` suffix
- Verify project ID or path is correct in annotations

### Rate Limiting
GitLab enforces rate limits:
- GitLab.com: 300 requests/minute for authenticated users
- Self-hosted: Configurable by administrator (default: 300 req/min)
- Check `RateLimit-Remaining` header in responses
- The relay automatically retries with exponential backoff

### Missing Annotations
Each action type requires specific annotations on PipelineRun/TaskRun:

```yaml
metadata:
  annotations:
    tekton.dev/git-repo: "namespace/project"
    tekton.dev/git-commit: "abc123..."
    tekton.dev/git-pr: "42"  # for MR comments
    tekton.dev/scm-issue: "15"  # for issue comments
```

### Project ID vs Project Path
GitLab APIs accept both project ID (numeric) and project path (namespace/project):
- Path format: `namespace/project` (must be URL-encoded in API calls)
- ID format: Numeric ID (find in project Settings > General)
- The relay automatically handles URL encoding

### Self-Hosted SSL Issues
For self-hosted GitLab with self-signed certificates:
```yaml
insecure_skip_verify: true  # Use only for testing
```
Production recommendation: Add CA certificate to cluster trust store instead.

### Scoped Labels
GitLab supports scoped labels (e.g., `status::success`, `pipeline::failed`):
```yaml
success_label: "status::passed"
failure_label: "status::failed"
```
Scoped labels automatically replace previous labels with same prefix.
