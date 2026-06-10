# Slack Notifier

The Slack notifier sends pipeline and task execution notifications to Slack channels via incoming webhooks.

## When to Use

- Send real-time build/deployment notifications to team channels
- Alert on-call teams about pipeline failures
- Post rich formatted messages with pipeline status and metadata
- Integrate Tekton events into your team's communication workflow

## Configuration

### Webhook URL Mode

```yaml
notifiers:
  slack:
    - name: team-deployments
      enabled: true
      auth:
        webhook_url_file: /secrets/slack/webhook-url  # path to mounted Kubernetes Secret
      channel: "#deployments"
      username: "Tekton Bot"
      icon_emoji: ":rocket:"
      when: ".State == \"failure\" || .State == \"success\""
      template: |
        *Pipeline:* {{.PipelineName}}
        *Status:* {{.State}}
        *Run:* {{.RunName}}
        {{if .TargetURL}}
        <{{.TargetURL}}|View Dashboard>
        {{end}}
```

### Bot Token Mode

Bot Token uses the Slack Web API (`chat.postMessage`) instead of Incoming Webhooks. This requires a Slack App with `chat:write` scope installed to your workspace.

```yaml
notifiers:
  slack:
    - name: team-deployments-bot
      enabled: true
      auth:
        bot_token:
          token_file: /secrets/slack/bot-token   # file containing xoxb- token
          channel_id: C0123456789                # channel ID (not name)
      username: "Tekton Bot"
      icon_emoji: ":rocket:"
      when: ".State == \"failure\" || .State == \"success\""
      template: |
        *Pipeline:* {{.PipelineName}}
        *Status:* {{.State}}
        *Run:* {{.RunName}}
        {{if .TargetURL}}
        <{{.TargetURL}}|View Dashboard>
        {{end}}
```

### Required Fields

- `name` — Unique identifier for this notifier instance
- `enabled` — Set to `true` to activate
- `auth` — Authentication block (choose one mode below)
- `when` — CEL expression to filter events (e.g., only notify on failures)

### Auth Fields — Webhook URL Mode

- `auth.webhook_url_file` — Path to Kubernetes Secret file containing the Slack webhook URL

### Auth Fields — Bot Token Mode

- `auth.bot_token.token_file` — Path to Kubernetes Secret file containing the `xoxb-` Bot Token
- `auth.bot_token.channel_id` — Slack channel ID to post to (e.g., `C0123456789`)

### Optional Fields

- `channel` — Override default channel (e.g., `#alerts`)
- `username` — Bot display name
- `icon_emoji` — Bot avatar emoji (e.g., `:robot_face:`)
- `template` — Go text/template for custom message formatting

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

# Only production namespace failures
when: ".State == \"failure\" && .Namespace == \"production\""

# Specific pipeline failures
when: ".State == \"failure\" && .PipelineName == \"deploy-app\""
```

### Conditional Templates

Use Go template conditionals for dynamic content:

```yaml
template: |
  {{if eq .State "success"}}:white_check_mark:{{else}}:x:{{end}} *{{.PipelineName}}* {{.State}}
  
  *Run:* `{{.RunName}}`
  {{if .CommitSHA}}*Commit:* `{{.CommitSHA}}`{{end}}
  {{if .PRNumber}}*PR:* #{{.PRNumber}}{{end}}
  
  {{if .Results}}
  *Results:*
  {{range .Results}}- {{.Name}}: {{.Value}}
  {{end}}{{end}}
  
  {{if .TargetURL}}<{{.TargetURL}}|View in Dashboard>{{end}}
```

### Markdown Formatting

Slack supports [mrkdwn formatting](https://api.slack.com/reference/surfaces/formatting):

- **Bold**: `*text*`
- _Italic_: `_text_`
- `Code`: `` `text` ``
- Links: `<url|text>`
- Emoji: `:emoji_name:`

### Multiple Instances

Configure multiple Slack notifiers for different teams or severity levels:

```yaml
notifiers:
  slack:
    - name: team-alerts
      enabled: true
      auth:
        webhook_url_file: /secrets/slack/team-webhook
      channel: "#team-builds"
      when: ".State == \"success\" || .State == \"failure\""
      
    - name: oncall-critical
      enabled: true
      auth:
        webhook_url_file: /secrets/slack/oncall-webhook
      channel: "#oncall"
      when: ".State == \"failure\" && .Namespace == \"production\""
      template: |
        :rotating_light: *PRODUCTION FAILURE* :rotating_light:
        *Pipeline:* {{.PipelineName}}
        *Namespace:* {{.Namespace}}
        <{{.TargetURL}}|Investigate Now>
```

## Secret Management

### Webhook URL Secret

The `auth.webhook_url_file` should point to a mounted Kubernetes Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: slack-webhook
  namespace: tekton-pipelines
type: Opaque
stringData:
  webhook_url: "https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
```

Mount in the relay deployment:

```yaml
volumeMounts:
  - name: slack-secret
    mountPath: /secrets/slack
    readOnly: true
volumes:
  - name: slack-secret
    secret:
      secretName: slack-webhook
```

### Bot Token Secret

For Bot Token mode, store the `xoxb-` token in a Kubernetes Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: slack-bot-token
  namespace: tekton-pipelines
type: Opaque
stringData:
  token: "xoxb-YOUR-BOT-TOKEN-HERE"
```

Mount in the relay deployment:

```yaml
volumeMounts:
  - name: slack-bot-secret
    mountPath: /secrets/slack
    readOnly: true
volumes:
  - name: slack-bot-secret
    secret:
      secretName: slack-bot-token
```

### Bot Token Setup

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and create a new App
2. Navigate to **OAuth & Permissions** → **Bot Token Scopes** → add `chat:write`
3. Click **Install to Workspace** and authorize
4. Copy the **Bot User OAuth Token** (`xoxb-...`)
5. Invite the bot to the target channel: `/invite @YourBotName`
6. Get the channel ID: right-click the channel → **View channel details** → copy the ID at the bottom
