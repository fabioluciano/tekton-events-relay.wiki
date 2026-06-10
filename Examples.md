# Examples

Real-world configuration examples for Tekton Events Relay.

## Complete Configuration Reference

For a comprehensive example showing **all available configuration fields** with detailed comments and explanations, see:

**[`examples/config.yaml`](examples/config.yaml)**

This file demonstrates:
- HTTP server configuration (ports, timeouts, rate limits, authentication)
- Event filtering and accumulation settings
- All 6 SCM provider configurations (GitHub, GitLab, Bitbucket, Azure DevOps, Gitea, SourceHut)
- All 6 notifier integrations (Slack, Teams, Discord, PagerDuty, Datadog, Generic Webhook)
- Action types, CEL expressions, and Go templates
- Authentication patterns (tokens, GitHub App, HMAC, OAuth)
- Observability settings (logging, metrics, tracing)

---

## Quick Start Examples

### GitHub Commit Status

```yaml
scm:
  github:
    - name: main-instance
      enabled: true
      auth:
        secret_file: /etc/secrets/github-token
      actions:
        - name: commit-status
          type: commit_status
          enabled: true
          when: 'event.Resource == "pipelinerun"'
```

### Slack Notifications for Failures

```yaml
notifiers:
  slack:
    - name: failures
      enabled: true
      webhook_url_file: /etc/secrets/slack-webhook
      channel: "#ci-alerts"
      when: 'event.State == "failure"'
      template: |
        :x: *Pipeline Failed*
        *Run:* {{.RunName}}
        *Commit:* {{.CommitSHA}}
        {{if .TargetURL}}<{{.TargetURL}}|View Logs>{{end}}
```

### Production Deployment Status

```yaml
scm:
  github:
    - name: main
      enabled: true
      actions:
        - name: deployment-status
          type: deployment_status
          enabled: true
          when: 'event.PipelineName.startsWith("deploy-") && stateIn("running", "success", "failure")'
          filter:
            pipelines:
              allow: ["deploy-production"]
```

---

## Common Patterns

### Multi-Provider Setup

Configure multiple SCM providers simultaneously:

```yaml
scm:
  github:
    - name: cloud
      enabled: true
      base_url: https://api.github.com
      # ...
  
  gitlab:
    - name: self-hosted
      enabled: true
      base_url: https://gitlab.company.com/api/v4
      # ...
```

### Event Filtering with CEL

Target specific pipelines, namespaces, or states:

```yaml
when: 'event.Namespace == "production" && event.State == "failure"'
when: 'event.PipelineName.startsWith("release-") && stateIn("success", "failure")'
when: 'event.Resource == "taskrun" && event.TaskName.contains("security-scan")'
```

### Template Customization

Customize notification messages with Go templates:

```yaml
template: |
  ## Pipeline {{.State}}
  
  | Field | Value |
  |-------|-------|
  | Run | {{.RunName}} |
  | Pipeline | {{.PipelineName}} |
  | Namespace | {{.Namespace}} |
  | Commit | {{.CommitSHA}} |
  | Repo | {{.Repo.Owner}}/{{.Repo.Name}} |
  
  {{if .TargetURL}}[View Dashboard]({{.TargetURL}}){{end}}
```

---

## See Also

- [Installation Guide](Installation) — Deploy to Kubernetes
- [Configuration Reference](Configuration-Reference) — All configuration options
- [CEL Expressions](CEL-Expressions) — Event filtering and routing
- [Architecture](Architecture) — System design and components
