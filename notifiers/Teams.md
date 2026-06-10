# Microsoft Teams Notifier

The Teams notifier sends pipeline and task execution notifications to Microsoft Teams channels via incoming webhooks.

## When to Use

- Integrate Tekton events into Microsoft Teams workflows
- Alert enterprise teams about pipeline status
- Send formatted notifications with Adaptive Cards
- Centralize build/deployment alerts in Teams channels

## Configuration

```yaml
notifiers:
  teams:
    - name: devops-channel
      enabled: true
      auth:
        webhook_url_file: /secrets/teams/webhook-url
        webhook_url_key: webhook_url  # optional, defaults to "webhook_url"
      when: ".State == \"failure\" || .State == \"success\""
      template: |
        {
          "@type": "MessageCard",
          "@context": "https://schema.org/extensions",
          "summary": "Pipeline {{.State}}",
          "themeColor": "{{if eq .State \"success\"}}00FF00{{else}}FF0000{{end}}",
          "title": "{{.PipelineName}} - {{.State}}",
          "sections": [{
            "facts": [
              {"name": "Run", "value": "{{.RunName}}"},
              {"name": "Namespace", "value": "{{.Namespace}}"},
              {{if .CommitSHA}}{"name": "Commit", "value": "{{.CommitSHA}}"},{{end}}
              {"name": "Status", "value": "{{.State}}"}
            ]
          }],
          "potentialAction": [{
            "@type": "OpenUri",
            "name": "View Dashboard",
            "targets": [{"os": "default", "uri": "{{.TargetURL}}"}]
          }]
        }
```

### Required Fields

- `name` — Unique identifier for this notifier instance
- `enabled` — Set to `true` to activate
- `auth.webhook_url_file` — Path to Kubernetes Secret file containing the Teams webhook URL
- `when` — CEL expression to filter events

### Optional Fields

- `auth.webhook_url_key` — Secret key name (default: `webhook_url`)
- `template` — Go text/template for custom JSON payload formatting

## Template Variables

The `template` field supports Go text/template syntax with access to the full Event object:

| Variable | Type | Description |
|----------|------|-------------|
| `.State` | string | Execution state: `pending`, `running`, `success`, `failure`, `error`, `canceled`, `done` |
| `.RunName` | string | TaskRun or PipelineRun name |
| `.RunID` | string | Unique identifier (Kubernetes UID) |
| `.Namespace` | string | Kubernetes namespace |
| `.TaskName` | string | Referenced Task spec name |
| `.PipelineName` | string | Referenced Pipeline spec name |
| `.PipelineTaskName` | string | Task name within Pipeline |
| `.EventListenerName` | string | EventListener that processed the trigger |
| `.TriggerName` | string | Tekton Trigger name |
| `.Context` | string | Check name (e.g., `tekton/build`) |
| `.Description` | string | Human-readable status message |
| `.TargetURL` | string | Link to Tekton Dashboard |
| `.CommitSHA` | string | Git commit SHA |
| `.Repo.Owner` | string | Repository owner/organization |
| `.Repo.Name` | string | Repository name |
| `.Repo.Workspace` | string | Bitbucket workspace |
| `.Repo.Project` | string | Bitbucket/Azure project |
| `.Repo.Org` | string | Azure DevOps organization |
| `.PRNumber` | *int | Pull request number (nil if not available) |
| `.IssueNumber` | *int | Issue number (nil if not available) |
| `.Results` | []Result | Task/Pipeline results (`.Name`, `.Value` fields) |
| `.StartedAt` | time.Time | Execution start time |
| `.FinishedAt` | time.Time | Execution completion time |
| `.TaskCount` | int | Number of child tasks executed |
| `.IsFinally` | bool | True if task is in finally block |

## Advanced Usage

### CEL Filtering

The `when` field uses [CEL (Common Expression Language)](https://github.com/google/cel-spec) to conditionally send notifications:

```yaml
# Only notify on failures
when: ".State == \"failure\""

# Notify on completion (success or failure)
when: ".State == \"success\" || .State == \"failure\""

# Only production namespace
when: ".Namespace == \"production\""

# Specific pipeline with results
when: ".PipelineName == \"deploy\" && size(.Results) > 0"
```

### Adaptive Cards

Teams supports [Adaptive Cards](https://adaptivecards.io/) for rich interactive messages:

```yaml
template: |
  {
    "type": "message",
    "attachments": [{
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
        "type": "AdaptiveCard",
        "version": "1.4",
        "body": [
          {
            "type": "TextBlock",
            "size": "Large",
            "weight": "Bolder",
            "text": "{{.PipelineName}}"
          },
          {
            "type": "FactSet",
            "facts": [
              {"title": "Status", "value": "{{.State}}"},
              {"title": "Run", "value": "{{.RunName}}"},
              {"title": "Namespace", "value": "{{.Namespace}}"}
              {{if .CommitSHA}},{"title": "Commit", "value": "{{.CommitSHA}}"}{{end}}
            ]
          }
        ],
        "actions": [
          {
            "type": "Action.OpenUrl",
            "title": "View Dashboard",
            "url": "{{.TargetURL}}"
          }
        ]
      }
    }]
  }
```

### Conditional Formatting

Dynamically set card colors and content based on state:

```yaml
template: |
  {
    "@type": "MessageCard",
    "@context": "https://schema.org/extensions",
    "themeColor": "{{if eq .State \"success\"}}28A745{{else if eq .State \"failure\"}}DC3545{{else}}FFC107{{end}}",
    "title": "{{if eq .State \"success\"}}✅{{else if eq .State \"failure\"}}❌{{else}}⚠️{{end}} {{.PipelineName}}",
    "sections": [{
      "activityTitle": "{{.Description}}",
      "facts": [
        {"name": "Pipeline", "value": "{{.PipelineName}}"},
        {"name": "Status", "value": "**{{.State | ToUpper}}**"},
        {"name": "Run Name", "value": "`{{.RunName}}`"}
        {{if .PRNumber}},{"name": "Pull Request", "value": "#{{.PRNumber}}"}{{end}}
        {{if .Results}},{"name": "Results", "value": "{{range .Results}}{{.Name}}={{.Value}} {{end}}"}{{end}}
      ],
      "markdown": true
    }],
    "potentialAction": [{
      "@type": "OpenUri",
      "name": "View in Tekton Dashboard",
      "targets": [{"os": "default", "uri": "{{.TargetURL}}"}]
    }]
  }
```

### Multiple Channels

Configure different Teams channels for different event types:

```yaml
notifiers:
  teams:
    - name: general-builds
      enabled: true
      auth:
        webhook_url_file: /secrets/teams/general-webhook
      when: ".State == \"success\""
      
    - name: failure-alerts
      enabled: true
      auth:
        webhook_url_file: /secrets/teams/alerts-webhook
      when: ".State == \"failure\""
      template: |
        {
          "@type": "MessageCard",
          "themeColor": "FF0000",
          "title": "🚨 Pipeline Failure",
          "text": "**{{.PipelineName}}** failed in namespace **{{.Namespace}}**",
          "potentialAction": [{
            "@type": "OpenUri",
            "name": "Investigate",
            "targets": [{"os": "default", "uri": "{{.TargetURL}}"}]
          }]
        }
```

## Secret Management

The `auth.webhook_url_file` should point to a mounted Kubernetes Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: teams-webhook
  namespace: tekton-pipelines
type: Opaque
stringData:
  webhook_url: "https://outlook.office.com/webhook/YOUR-WEBHOOK-URL"
```

Mount in the relay deployment:

```yaml
volumeMounts:
  - name: teams-secret
    mountPath: /secrets/teams
    readOnly: true
volumes:
  - name: teams-secret
    secret:
      secretName: teams-webhook
```

## JSON Formatting Notes

- The template must produce valid JSON
- Use `{{if .Field}}...{{end}}` carefully to avoid trailing commas
- Escape quotes in string values: `\"`
- Test templates with various event states to ensure valid JSON output
