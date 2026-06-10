# GitHub

GitHub integration provides comprehensive support for commit statuses, pull request interactions, issue management, and more.

## Overview

Supported actions:
- `commit_status` - Update commit status checks
- `pr_comment` - Post comments on pull requests
- `issue_comment` - Post comments on issues
- `check_run` - Create GitHub Check Runs
- `deployment_status` - Update deployment statuses
- `label` - Add/remove labels on PRs/issues
- `discussion_comment` - Post comments on GitHub Discussions

## Authentication

GitHub supports multiple authentication methods:

### Personal Access Token (PAT)
Create a classic token or fine-grained PAT with the following scopes:
- `repo` - Full repository access (includes statuses, PRs, issues)
- `write:discussion` - For discussion comments (optional)

### GitHub App
For organization-wide deployments, create a GitHub App with permissions:
- Commit statuses: Read & Write
- Pull requests: Read & Write
- Issues: Read & Write
- Discussions: Read & Write (optional)

## Configuration

```yaml
scm:
  github:
    - name: main-instance
      enabled: true
      token: "${GITHUB_TOKEN}"
      base_url: "https://api.github.com"  # or GitHub Enterprise URL
      insecure_skip_verify: false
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
            Pipeline {{.Context}} finished with state: **{{.State}}**
            {{if .TargetURL}}[View Results]({{.TargetURL}}){{end}}
            
        - name: check-run
          type: check_run
          enabled: true
          when: 'event.Resource == "pipelinerun"'
          
        - name: deployment-status
          type: deployment_status
          enabled: true
          when: 'event.Namespace == "production"'
          
        - name: label
          type: label
          enabled: true
          success_label: "ci:passed"
          failure_label: "ci:failed"
          
        - name: discussion-comment
          type: discussion_comment
          enabled: false
          when: 'event.State == "success"'
          template: |
            Release pipeline completed successfully!
            **Version:** {{.RunName}}
```

## Action Types

| Action Type | Description | Required Annotations | API Endpoint |
|------------|-------------|---------------------|--------------|
| `commit_status` | Updates commit status checks visible in PR and commit views | `tekton.dev/git-repo`, `tekton.dev/git-commit` | `POST /repos/{owner}/{repo}/statuses/{sha}` |
| `pr_comment` | Posts a comment on a pull request | `tekton.dev/git-repo`, `tekton.dev/git-pr` | `POST /repos/{owner}/{repo}/issues/{pr}/comments` |
| `issue_comment` | Posts a comment on an issue | `tekton.dev/git-repo`, `tekton.dev/scm-issue` | `POST /repos/{owner}/{repo}/issues/{issue}/comments` |
| `check_run` | Creates a GitHub Check Run with detailed status | `tekton.dev/git-repo`, `tekton.dev/git-commit` | `POST /repos/{owner}/{repo}/check-runs` |
| `deployment_status` | Updates deployment status for environments | `tekton.dev/git-repo`, `tekton.dev/git-commit`, `tekton.dev/scm-deployment` | `POST /repos/{owner}/{repo}/deployments/{id}/statuses` |
| `label` | Adds or removes labels on PRs or issues | `tekton.dev/git-repo`, `tekton.dev/git-pr` or `tekton.dev/scm-issue` | `POST /repos/{owner}/{repo}/issues/{number}/labels` |
| `discussion_comment` | Posts to GitHub Discussions (GraphQL) | `tekton.dev/git-repo`, `tekton.dev/scm-discussion` | GraphQL mutation `addDiscussionComment` |

## CEL Expression Support

Available fields in `when` expressions:

- `event.Resource` - "pipelinerun" or "taskrun"
- `event.RunName` - Name of the run
- `event.Namespace` - Kubernetes namespace
- `event.State` - "success", "failure", "error", "pending", "running"
- `event.Reason` - Detailed reason for state
- `event.CommitSHA` - Git commit hash
- `event.Repo.Owner` - Repository owner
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
- Verify token has correct scopes (`repo` for most operations)
- Check token hasn't expired (classic tokens don't expire, fine-grained do)
- Ensure token is from correct GitHub instance (Cloud vs Enterprise)

### 404 Not Found
- Verify repository exists and token has access
- Check repository owner/name in annotations match exactly
- For Enterprise: confirm `base_url` points to correct instance

### Rate Limiting
GitHub enforces rate limits:
- Classic OAuth/PAT: 5,000 requests/hour
- GitHub App: 5,000 requests/hour per installation
- Check `X-RateLimit-Remaining` header in responses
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

### Check Runs Not Appearing
- Ensure GitHub App has "Checks: Read & Write" permission
- Verify `tekton.dev/git-commit` annotation is present and valid
- Check that repository has GitHub Checks enabled (not disabled in settings)

### Discussion Comments Failing
- Verify repository has Discussions feature enabled
- Token needs `write:discussion` scope or GitHub App needs Discussions permission
- Ensure `tekton.dev/scm-discussion` annotation contains valid discussion ID
