# Discord Notifier

The Discord notifier sends pipeline and task execution notifications to Discord channels via webhooks.

## When to Use

- Send build/deployment notifications to development teams on Discord
- Alert gaming/community teams about pipeline status
- Post rich embedded messages with status updates
- Integrate CI/CD events into Discord collaboration workflows

## Configuration

### Webhook URL Mode

```yaml
notifiers:
  discord:
    - name: dev-notifications
      enabled: true
      auth:
        webhook_url_file: /secrets/discord/webhook-url  # path to mounted Kubernetes Secret
      username: "Tekton CI"
      when: ".State == \"failure\" || .State == \"success\""
      template: |
        {
          "embeds": [{
            "title": "{{.PipelineName}} - {{.State}}",
            "description": "{{.Description}}",
            "color": {{if eq .State "success"}}3066993{{else}}15158332{{end}},
            "fields": [
              {"name": "Run", "value": "`{{.RunName}}`", "inline": true},
              {"name": "Namespace", "value": "`{{.Namespace}}`", "inline": true}
              {{if .CommitSHA}},{"name": "Commit", "value": "`{{.CommitSHA}}`", "inline": false}{{end}}
            ],
            "url": "{{.TargetURL}}",
            "timestamp": "{{.FinishedAt.Format "2006-01-02T15:04:05Z07:00"}}"
          }]
        }
```

### Bot Token Mode

Bot Token uses the Discord REST API (`POST /channels/{channel_id}/messages`) instead of Webhook URLs. This requires a bot application with `Send Messages` permission in the target channel.

```yaml
notifiers:
  discord:
    - name: dev-notifications-bot
      enabled: true
      auth:
        bot_token:
          token_file: /secrets/discord/bot-token  # file containing the bot token
          channel_id: "123456789012345678"         # channel snowflake ID (string)
      username: "Tekton CI"
      when: ".State == \"failure\" || .State == \"success\""
      template: |
        {
          "embeds": [{
            "title": "{{.PipelineName}} - {{.State}}",
            "description": "{{.Description}}",
            "color": {{if eq .State "success"}}3066993{{else}}15158332{{end}},
            "fields": [
              {"name": "Run", "value": "`{{.RunName}}`", "inline": true},
              {"name": "Namespace", "value": "`{{.Namespace}}`", "inline": true}
            ],
            "url": "{{.TargetURL}}"
          }]
        }
```

### Required Fields

- `name` — Unique identifier for this notifier instance
- `enabled` — Set to `true` to activate
- `auth` — Authentication block (choose one mode below)
- `when` — CEL expression to filter events

### Auth Fields — Webhook URL Mode

- `auth.webhook_url_file` — Path to Kubernetes Secret file containing the Discord webhook URL

### Auth Fields — Bot Token Mode

- `auth.bot_token.token_file` — Path to Kubernetes Secret file containing the Discord Bot Token
- `auth.bot_token.channel_id` — Discord channel snowflake ID to post to (quoted string, e.g., `"123456789012345678"`)

### Optional Fields

- `username` — Bot display name in Discord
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

# Production failures only
when: ".State == \"failure\" && .Namespace == \"production\""

# Specific pipelines
when: ".PipelineName.startsWith(\"deploy-\")"
```

### Rich Embeds

Discord supports [rich embeds](https://discord.com/developers/docs/resources/channel#embed-object) with colors, fields, thumbnails, and more:

```yaml
template: |
  {
    "embeds": [{
      "title": "{{if eq .State \"success\"}}✅{{else if eq .State \"failure\"}}❌{{else}}⚠️{{end}} {{.PipelineName}}",
      "description": "**Status:** {{.State | ToUpper}}\n**Run:** `{{.RunName}}`",
      "color": {{if eq .State "success"}}3066993{{else if eq .State "failure"}}15158332{{else}}16776960{{end}},
      "fields": [
        {"name": "Pipeline", "value": "{{.PipelineName}}", "inline": true},
        {"name": "Namespace", "value": "{{.Namespace}}", "inline": true},
        {"name": "State", "value": "{{.State}}", "inline": true}
        {{if .CommitSHA}},{"name": "Commit", "value": "[`{{.CommitSHA | slice 0 7}}`](https://github.com/{{.Repo.Owner}}/{{.Repo.Name}}/commit/{{.CommitSHA}})", "inline": true}{{end}}
        {{if .PRNumber}},{"name": "Pull Request", "value": "[#{{.PRNumber}}](https://github.com/{{.Repo.Owner}}/{{.Repo.Name}}/pull/{{.PRNumber}})", "inline": true}{{end}}
      ],
      "url": "{{.TargetURL}}",
      "timestamp": "{{.FinishedAt.Format "2006-01-02T15:04:05Z07:00"}}",
      "footer": {
        "text": "Tekton Events Relay"
      }
    }]
  }
```

### Color Codes

Discord uses decimal color codes:

- **Green** (success): `3066993` (hex `#2ECC71`)
- **Red** (failure): `15158332` (hex `#E74C3C`)
- **Yellow** (warning): `16776960` (hex `#FFFF00`)
- **Blue** (info): `3447003` (hex `#3498DB`)
- **Gray** (pending): `9807270` (hex `#95A5A6`)

### Results Display

Show TaskRun/PipelineRun results in embed fields:

```yaml
template: |
  {
    "embeds": [{
      "title": "{{.PipelineName}} - {{.State}}",
      "fields": [
        {"name": "Run", "value": "`{{.RunName}}`", "inline": true},
        {"name": "Status", "value": "{{.State}}", "inline": true}
        {{range .Results}},{"name": "Result: {{.Name}}", "value": "`{{.Value}}`", "inline": false}{{end}}
      ],
      "color": {{if eq .State "success"}}3066993{{else}}15158332{{end}},
      "url": "{{.TargetURL}}"
    }]
  }
```

### Simple Text Messages

For basic notifications without embeds:

```yaml
template: |
  {
    "content": "{{if eq .State \"success\"}}✅{{else}}❌{{end}} **{{.PipelineName}}** {{.State}} in `{{.Namespace}}` - <{{.TargetURL}}|View>"
  }
```

### Multiple Channels

Route different events to different Discord channels:

```yaml
notifiers:
  discord:
    - name: success-notifications
      enabled: true
      auth:
        webhook_url_file: /secrets/discord/success-webhook
      username: "CI Bot"
      when: ".State == \"success\""
      template: |
        {"content": "✅ **{{.PipelineName}}** succeeded!"}
      
    - name: failure-alerts
      enabled: true
      auth:
        webhook_url_file: /secrets/discord/alerts-webhook
      username: "Alert Bot"
      when: ".State == \"failure\""
      template: |
        {
          "content": "@here Pipeline failure detected!",
          "embeds": [{
            "title": "🚨 {{.PipelineName}} Failed",
            "description": "{{.Description}}",
            "color": 15158332,
            "fields": [
              {"name": "Run", "value": "`{{.RunName}}`"},
              {"name": "Namespace", "value": "`{{.Namespace}}`"}
            ],
            "url": "{{.TargetURL}}"
          }]
        }
```

## Secret Management

### Webhook URL Secret

The `auth.webhook_url_file` should point to a mounted Kubernetes Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: discord-webhook
  namespace: tekton-pipelines
type: Opaque
stringData:
  webhook_url: "https://discord.com/api/webhooks/YOUR-WEBHOOK-ID/YOUR-WEBHOOK-TOKEN"
```

Mount in the relay deployment:

```yaml
volumeMounts:
  - name: discord-secret
    mountPath: /secrets/discord
    readOnly: true
volumes:
  - name: discord-secret
    secret:
      secretName: discord-webhook
```

### Bot Token Secret

For Bot Token mode, store the bot token in a Kubernetes Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: discord-bot-token
  namespace: tekton-pipelines
type: Opaque
stringData:
  token: "YOUR_DISCORD_BOT_TOKEN_HERE"
```

Mount in the relay deployment:

```yaml
volumeMounts:
  - name: discord-bot-secret
    mountPath: /secrets/discord
    readOnly: true
volumes:
  - name: discord-bot-secret
    secret:
      secretName: discord-bot-token
```

### Bot Token Setup

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and create a New Application
2. Navigate to **Bot** → click **Reset Token** → copy the token
3. Under **Bot Permissions**, enable `Send Messages`
4. Go to **OAuth2 → URL Generator** → select `bot` scope + `Send Messages` permission → copy the invite URL
5. Open the invite URL to add the bot to your server
6. Get the channel ID: enable Developer Mode in Discord settings, then right-click the channel → **Copy Channel ID**

## Markdown Formatting

Discord supports markdown in embed descriptions and field values:

- **Bold**: `**text**`
- _Italic_: `*text*` or `_text_`
- `Code`: `` `text` ``
- Code blocks: ` ```text``` `
- Links: `[text](url)`
- Mentions: `@user`, `@here`, `@everyone` (use sparingly)

## JSON Formatting Notes

- The template must produce valid JSON
- Use `{{if .Field}}...{{end}}` carefully to avoid trailing commas
- Escape quotes in string values: `\"`
- Test templates to ensure valid JSON output
