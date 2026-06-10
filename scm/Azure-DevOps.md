# Azure DevOps

Azure DevOps integration supports commit statuses, pull request comments, and work item labels for both Cloud and Server deployments.

## Overview

Supported actions:
- `commit_status` - Update commit status for Git repositories
- `pr_comment` - Post comments on pull requests
- `label` - Add tags to pull requests (displayed as labels)

**Note:** Azure DevOps uses a different terminology (e.g., "status" instead of "check", "thread" for comments).

## Authentication

### Personal Access Token (PAT)
Create a PAT with the following scopes:
- **Code (Status):** Read & Write - For commit statuses
- **Code (Pull Requests):** Read & Write - For PR comments
- **Work Items:** Read & Write - For labels (PR tags)

To create a PAT:
1. Go to User Settings > Personal Access Tokens
2. Click "New Token"
3. Select organization and expiration
4. Choose scopes listed above
5. Copy token (shown only once)

## Configuration

```yaml
scm:
  azure_devops:
    - name: main-instance
      enabled: true
      token: "${AZURE_TOKEN}"
      base_url: "https://dev.azure.com"  # Cloud
      # OR for Server: "https://azuredevops.company.example.com"
      genre: "tekton-ci"  # Groups statuses in UI
      insecure_skip_verify: false
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
          when: 'event.Resource == "pipelinerun"'
          
        - name: pr-comment
          type: pr_comment
          enabled: true
          when: 'stateIn("failure", "error")'
          template: |
            ## Pipeline {{.State}}
            **Run:** {{.RunName}}
            **Commit:** {{.CommitSHA}}
            {{if .TargetURL}}[View Results]({{.TargetURL}}){{end}}
            
        - name: label
          type: label
          enabled: true
          success_label: "build-passed"
          failure_label: "build-failed"
          when: 'event.Resource == "pipelinerun" && event.Repo.Owner == "myorg"'
```

## Action Types

| Action Type | Description | Required Annotations | API Endpoint |
|------------|-------------|---------------------|--------------|
| `commit_status` | Updates Git commit status grouped by genre | `tekton.dev/git-repo`, `tekton.dev/git-commit` | `POST /{org}/{project}/_apis/git/repositories/{repo}/commits/{sha}/statuses?api-version=6.0` |
| `pr_comment` | Posts a comment thread on a pull request | `tekton.dev/git-repo`, `tekton.dev/git-pr` | `POST /{org}/{project}/_apis/git/repositories/{repo}/pullRequests/{pr}/threads?api-version=6.0` |
| `label` | Adds tags to pull requests (shown as labels in UI) | `tekton.dev/git-repo`, `tekton.dev/git-pr` | `POST /{org}/{project}/_apis/git/repositories/{repo}/pullRequests/{pr}/labels?api-version=6.0` |

## Genre Field

The `genre` field is unique to Azure DevOps and serves as a namespace for commit statuses:

```yaml
genre: "tekton-ci"
```

- Groups multiple status contexts under one identifier
- Displayed as category in Azure DevOps UI
- Prevents status collision when multiple CI systems report
- Recommended format: `{tool}-{purpose}` (e.g., `tekton-ci`, `external-build`)

## CEL Expression Support

Available fields in `when` expressions:

- `event.Resource` - "pipelinerun" or "taskrun"
- `event.RunName` - Name of the run
- `event.Namespace` - Kubernetes namespace
- `event.State` - "success", "failure", "error", "pending", "running"
- `event.Reason` - Detailed reason for state
- `event.CommitSHA` - Git commit hash
- `event.Repo.Owner` - Azure DevOps organization name
- `event.Repo.Name` - Repository name (not project)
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
- Verify PAT has correct scopes (Code Status, Code PR, Work Items)
- Check PAT hasn't expired (maximum 1 year for full access)
- Ensure PAT is from correct organization
- For Server: verify base URL matches on-premises instance

### 404 Not Found
- Verify organization, project, and repository names are correct
- Check repository format in annotation: `org/project/repo` or `project/repo`
- For Cloud: ensure base URL is `https://dev.azure.com` (no organization in URL)
- For Server: confirm base URL points to correct instance

### 403 Forbidden
- PAT missing required scopes - regenerate with correct permissions
- Repository access denied - ensure PAT owner has repository access
- Organization permissions - verify user is member of organization

### Rate Limiting
Azure DevOps enforces rate limits:
- Cloud: 200 requests per user per minute per organization
- Server: Configurable by administrator
- Check `X-RateLimit-Remaining` header in responses
- The relay automatically retries with exponential backoff

### Missing Annotations
Each action type requires specific annotations on PipelineRun/TaskRun:

```yaml
metadata:
  annotations:
    # Full format (recommended):
    tekton.dev/git-repo: "organization/project/repository"
    # OR short format (if project == repo):
    tekton.dev/git-repo: "project/repository"
    
    tekton.dev/git-commit: "abc123..."
    tekton.dev/git-pr: "42"  # for PR comments and labels
```

### Repository Annotation Format

Azure DevOps requires organization/project/repository structure:

```yaml
# Correct formats:
tekton.dev/git-repo: "myorg/myproject/myrepo"  # Full path
tekton.dev/git-repo: "myproject/myrepo"        # If org in base_url

# The relay extracts:
# - Organization: from base_url or first component
# - Project: middle or first component
# - Repository: last component
```

### Status Not Appearing in PR
- Verify `genre` field is set (groups statuses together)
- Check commit SHA matches PR head commit
- Ensure repository policies don't block external status checks
- Status contexts appear under "Checks" tab in PR view

### Comment Thread vs Comment
Azure DevOps uses "threads" for PR comments:
- Each comment creates a new thread
- Threads can be resolved/active
- The relay creates top-level threads (not replies)
- To reply to existing threads, use Azure DevOps UI

### Labels vs Tags
Azure DevOps calls them "labels" in the API but displays as "tags":
- Labels are simple strings (no color/description)
- No scoped labels like GitLab
- Labels persist across PR updates
- Maximum 100 labels per PR

### Cloud vs Server Differences

| Feature | Cloud | Server |
|---------|-------|---------|
| Base URL | `https://dev.azure.com` | `https://azuredevops.company.example.com` |
| API Version | 6.0+ | Varies (check version) |
| Authentication | PAT only | PAT, alternate credentials |
| Organization | In API path | In API path |
| Rate Limits | 200 req/min/user/org | Administrator configured |

### SSL Certificate Issues (Server)
For on-premises Azure DevOps Server with self-signed certificates:
```yaml
insecure_skip_verify: true  # Testing only
```
Production: Add CA certificate to cluster trust store.
