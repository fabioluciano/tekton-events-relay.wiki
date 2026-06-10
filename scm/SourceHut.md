# SourceHut

SourceHut integration supports commit status updates through the builds.sr.ht API. Due to SourceHut's email-based workflow, only commit statuses are supported.

## Overview

Supported actions:
- `commit_status` - Update build status for commits (via builds.sr.ht)

**Note:** SourceHut follows an email-based development workflow. Features like pull request comments, issues, and labels are not available through a traditional API. The relay supports commit statuses through the SourceHut Builds API.

## Authentication

### OAuth 2.0 Personal Access Token
Create a personal access token with the following scope:
1. Go to https://meta.sr.ht/oauth
2. Click "Register new OAuth client" or use existing
3. Generate token with scope:
   - `builds:write` - Submit build results and status updates

### Token Permissions
The token must have access to:
- Read repository information
- Write build status to builds.sr.ht

## Configuration

```yaml
scm:
  sourcehut:
    - name: main-instance
      enabled: true
      base_url: "https://builds.sr.ht"
      insecure_skip_verify: false
      auth:
        secretName: sourcehut-token
        # secretKey: token  # default key name
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
          when: 'event.Resource == "pipelinerun"'
          filter:
            pipelines:
              allow: ["ci-pipeline"]
```

## Action Types

| Action Type | Description | Required Annotations | API Endpoint |
|------------|-------------|---------------------|--------------|
| `commit_status` | Updates build status visible in git.sr.ht repository view | `tekton.dev/git-repo`, `tekton.dev/git-commit` | `POST /api/builds/{build_id}/status` |

**Note:** SourceHut's build status API differs from GitHub/GitLab. It associates statuses with build jobs rather than commits directly.

## CEL Expression Support

Available fields in `when` expressions:

- `event.Resource` - "pipelinerun" or "taskrun"
- `event.RunName` - Name of the run
- `event.Namespace` - Kubernetes namespace
- `event.State` - "success", "failure", "error", "pending", "running"
- `event.Reason` - Detailed reason for state
- `event.CommitSHA` - Git commit hash
- `event.Repo.Owner` - SourceHut username
- `event.Repo.Name` - Repository name
- `event.IsFinally` - Boolean indicating if TaskRun is in finally block

Helper functions:
- `stateIn("success", "failure")` - Check if state matches any value
- `event.RunName.startsWith("prefix")` - String prefix check
- `event.RunName.contains("substring")` - String contains check

## Template Variables

Not applicable for commit_status (uses predefined status format).

## Troubleshooting

### 401 Unauthorized
- Verify token has `builds:write` scope
- Check token hasn't been revoked
- Ensure token is from meta.sr.ht (not builds.sr.ht)
- Verify token format: `Bearer <token>`

### 404 Not Found
- Verify repository exists on git.sr.ht
- Check repository format: `~username/repo` (include tilde prefix)
- Ensure commit exists in repository
- Confirm base URL is `https://builds.sr.ht` (not git.sr.ht)

### Rate Limiting
SourceHut enforces rate limits:
- Standard: 1,000 requests per hour per token
- Limits apply per service (builds.sr.ht, git.sr.ht separately)
- Check `X-RateLimit-Remaining` header
- The relay automatically retries with exponential backoff

### Missing Annotations
Commit status requires annotations on PipelineRun/TaskRun:

```yaml
metadata:
  annotations:
    tekton.dev/git-repo: "~username/repo"  # Note: tilde prefix required
    tekton.dev/git-commit: "abc123..."     # Full 40-char SHA
```

### Repository Format
SourceHut uses tilde-prefixed usernames:

```yaml
# Correct:
tekton.dev/git-repo: "~myusername/myrepo"

# Incorrect:
tekton.dev/git-repo: "myusername/myrepo"  # Missing tilde
tekton.dev/git-repo: "~myusername/myrepo.git"  # Don't include .git
```

### Build Status Not Appearing
- SourceHut build statuses require a build job ID
- Status updates are associated with builds, not raw commits
- The relay attempts to create/update build records automatically
- For best results, trigger builds through builds.sr.ht webhooks

### Email Workflow vs API
SourceHut's design philosophy emphasizes email-based workflows:

| Feature | Available | Alternative |
|---------|-----------|-------------|
| Commit Status | ✅ API | builds.sr.ht |
| Pull Requests | ❌ No API | Email patches to mailing lists |
| Issue Comments | ❌ No API | todo.sr.ht tickets via email |
| Labels | ❌ No API | Ticket tracker categories |
| Code Review | ❌ No API | Email discussion threads |

### Integration Patterns

**For CI/CD Status:**
```yaml
# Use commit_status to report build results
actions:
  - name: ci-status
    type: commit_status
    enabled: true
    when: 'event.Resource == "pipelinerun"'
```

**For Notifications:**
- Use SourceHut's email notifications (not webhook-based)
- Configure mailing list subscriptions for build results
- The relay's commit status updates appear in git.sr.ht UI

### Builds Service Integration

SourceHut Builds (builds.sr.ht) workflow:
1. Commit pushed to git.sr.ht
2. Webhook triggers external CI (Tekton)
3. Tekton runs pipeline
4. Relay posts status to builds.sr.ht
5. Status visible in git.sr.ht repository view

**Build Manifest:**
The relay doesn't submit build manifests (`.build.yml`). It only reports status for externally-run builds.

### Self-Hosted SourceHut
For self-hosted instances:
```yaml
base_url: "https://builds.sourcehut.company.example.com"
```

Ensure your instance has:
- Builds service enabled
- OAuth configured
- API access enabled (check `config.ini`)

### Minimal Configuration Example

Since SourceHut only supports commit statuses, a typical configuration is simple:

```yaml
scm:
  sourcehut:
    - name: production
      enabled: true
      base_url: "https://builds.sr.ht"
      auth:
        secretName: sourcehut-token
      actions:
        - name: report-status
          type: commit_status
          enabled: true
```

### Differences from Other SCM Providers

| Feature | GitHub/GitLab | Bitbucket | SourceHut |
|---------|---------------|-----------|-----------|
| Commit Status | ✅ | ✅ | ✅ |
| PR/MR Comments | ✅ | ✅ | ❌ (email-based) |
| Issue Comments | ✅ | Limited | ❌ (todo.sr.ht) |
| Labels | ✅ | ✅ | ❌ |
| Check Runs | GitHub only | ❌ | ❌ |
| Discussions | GitHub only | ❌ | ❌ (mailing lists) |

### Why Limited API?

SourceHut's philosophy prioritizes:
- Decentralized, email-based collaboration
- Git-native workflows (patches via `git send-email`)
- Mailing lists for discussion
- Minimal JavaScript and API dependencies

The builds.sr.ht API exists specifically for CI/CD integration, which is why commit status is the primary supported feature.

### Resources

- SourceHut Builds API: https://man.sr.ht/builds.sr.ht/api.md
- OAuth Setup: https://man.sr.ht/meta.sr.ht/oauth.md
- Git Service: https://man.sr.ht/git.sr.ht/
- Email Workflow Guide: https://git-send-email.io/
