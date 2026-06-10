# Webhook Notifier

The Webhook notifier sends pipeline and task execution events to custom HTTP endpoints, enabling integration with any system that accepts webhooks.

## When to Use

- Integrate with custom internal systems and APIs
- Send events to platforms without native notifier support
- Trigger downstream automation workflows
- Forward events to message queues or event buses
- Build custom notification logic with your own services

## Configuration

```yaml
notifiers:
  webhook:
    - name: custom-api
      enabled: true
      url_file: /secrets/webhook/url
      url_key: url  # optional, defaults to "url"
      auth:
        type: bearer
        token_file: /secrets/webhook/token
      headers:
        Content-Type: application/json
        X-Custom-Header: tekton-events
      when: ".State == \"success\" || .State == \"failure\""
      transform: |
        {
          "event": "pipeline.\(.State)",
          "pipeline": .PipelineName,
          "status": .State,
          "namespace": .Namespace,
          "run": .RunName,
          "url": .TargetURL,
          "timestamp": .FinishedAt
        }
```

### Required Fields

- `name` — Unique identifier for this notifier instance
- `enabled` — Set to `true` to activate
- `url_file` — Path to Kubernetes Secret containing the webhook URL
- `when` — CEL expression to filter events

### Optional Fields

- `url_key` — Secret key name (default: `url`)
- `auth` — Authentication configuration (see [Authentication](#authentication))
- `headers` — Custom HTTP headers as key-value pairs
- `transform` — [gojq](https://github.com/itchyny/gojq) expression to transform the payload (see [Payload Transformation](#payload-transformation))

## Authentication

The `auth` field supports multiple authentication schemes:

### Bearer Token

```yaml
auth:
  type: bearer
  token_file: /secrets/webhook/token
```

Secret file should contain: `{"token": "your-bearer-token"}`

### Basic Auth

```yaml
auth:
  type: basic
  username_file: /secrets/webhook/username
  password_file: /secrets/webhook/password
```

### API Key Header

```yaml
auth:
  type: apikey
  token_file: /secrets/webhook/api-key
  header: X-API-Key
```

### HMAC Signature

```yaml
auth:
  type: hmac
  secret_file: /secrets/webhook/hmac-secret
```

The notifier computes an HMAC-SHA256 signature of the request body and includes it in the `X-Hub-Signature-256` header (GitHub-style format: `sha256=<hex>`).

## Template Variables

The default payload (when `transform` is not specified) is the full Event object serialized as JSON:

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

## Payload Transformation

The `transform` field uses [gojq](https://github.com/itchyny/gojq) expressions to reshape the Event object before sending.

### Basic Transformation

```yaml
transform: |
  {
    "type": "tekton.pipeline.\(.State)",
    "data": {
      "pipeline": .PipelineName,
      "run": .RunName,
      "namespace": .Namespace,
      "state": .State,
      "url": .TargetURL
    }
  }
```

### Conditional Fields

```yaml
transform: |
  {
    "pipeline": .PipelineName,
    "state": .State,
    "commit": (.CommitSHA // "unknown"),
    "pr": (.PRNumber // null),
    "results": (.Results | map({(.Name): .Value}) | add // {})
  }
```

### CloudEvents Format

```yaml
transform: |
  {
    "specversion": "1.0",
    "type": "dev.tekton.pipeline.\(.State)",
    "source": "/tekton/\(.Namespace)/\(.PipelineName)",
    "id": .RunID,
    "time": .FinishedAt,
    "datacontenttype": "application/json",
    "data": {
      "state": .State,
      "pipeline": .PipelineName,
      "run": .RunName,
      "namespace": .Namespace,
      "url": .TargetURL
    }
  }
```

### Compact Format

```yaml
transform: |
  "\(.PipelineName):\(.State) (\(.RunName)) - \(.TargetURL)"
```

### Array of Results

```yaml
transform: |
  {
    "event": "pipeline_completed",
    "pipeline": .PipelineName,
    "results": [.Results[] | {name: .Name, value: .Value}]
  }
```

## Advanced Usage

### CEL Filtering

The `when` field uses [CEL (Common Expression Language)](https://github.com/google/cel-spec) to conditionally send webhooks:

```yaml
# Only send failures
when: ".State == \"failure\""

# Send completion events (success or failure)
when: ".State == \"success\" || .State == \"failure\""

# Production pipelines only
when: ".Namespace == \"production\""

# Specific pipelines with results
when: ".PipelineName.startsWith(\"deploy-\") && size(.Results) > 0"
```

### Multiple Webhooks

Route different events to different endpoints:

```yaml
notifiers:
  webhook:
    - name: success-webhook
      enabled: true
      url_file: /secrets/webhook/success-url
      when: ".State == \"success\""
      transform: '{"status": "success", "pipeline": .PipelineName}'
    
    - name: failure-webhook
      enabled: true
      url_file: /secrets/webhook/failure-url
      when: ".State == \"failure\""
      auth:
        type: bearer
        token_file: /secrets/webhook/alert-token
      transform: |
        {
          "alert": "pipeline_failure",
          "severity": "high",
          "pipeline": .PipelineName,
          "namespace": .Namespace,
          "run": .RunName,
          "url": .TargetURL
        }
```

### Custom Headers

Add custom headers for routing or authentication:

```yaml
headers:
  Content-Type: application/json
  X-Event-Type: tekton-pipeline
  X-Source: tekton-events-relay
  X-Namespace: production
```

### Retry Logic

The webhook notifier automatically retries failed requests with exponential backoff (implementation-dependent). Configure timeouts via HTTP client settings in the relay configuration.

## Secret Management

The `url_file` and auth files should point to mounted Kubernetes Secrets:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: webhook-config
  namespace: tekton-pipelines
type: Opaque
stringData:
  url: "https://api.example.com/webhooks/tekton"
  token: "your-bearer-token"
```

Mount in the relay deployment:

```yaml
volumeMounts:
  - name: webhook-secret
    mountPath: /secrets/webhook
    readOnly: true
volumes:
  - name: webhook-secret
    secret:
      secretName: webhook-config
```

## Integration Examples

### Slack Incoming Webhook (Alternative)

```yaml
notifiers:
  webhook:
    - name: slack-custom
      enabled: true
      url_file: /secrets/slack/webhook-url
      when: ".State == \"failure\""
      headers:
        Content-Type: application/json
      transform: |
        {
          "text": "❌ Pipeline *\(.PipelineName)* failed in `\(.Namespace)`",
          "attachments": [{
            "color": "danger",
            "fields": [
              {"title": "Run", "value": .RunName, "short": true},
              {"title": "Status", "value": .State, "short": true}
            ],
            "actions": [{
              "type": "button",
              "text": "View Dashboard",
              "url": .TargetURL
            }]
          }]
        }
```

### Generic Event Bus

```yaml
notifiers:
  webhook:
    - name: event-bus
      enabled: true
      url_file: /secrets/eventbus/url
      auth:
        type: apikey
        token_file: /secrets/eventbus/api-key
        header: X-API-Key
      when: ".State == \"success\" || .State == \"failure\""
      transform: |
        {
          "event_type": "tekton.pipeline.\(.Resource).\(.State)",
          "timestamp": .FinishedAt,
          "payload": {
            "resource": .Resource,
            "state": .State,
            "pipeline": .PipelineName,
            "run": .RunName,
            "namespace": .Namespace
          }
        }
```

### Message Queue (RabbitMQ/Kafka HTTP Proxy)

```yaml
notifiers:
  webhook:
    - name: message-queue
      enabled: true
      url_file: /secrets/mq/url
      auth:
        type: basic
        username_file: /secrets/mq/username
        password_file: /secrets/mq/password
      headers:
        Content-Type: application/json
        X-Queue-Name: tekton-events
      when: "true"  # Send all events
      transform: |
        {
          "key": .RunID,
          "value": . | tojson
        }
```

## Best Practices

- **Validate endpoints**: Test webhook URLs before production use
- **Secure secrets**: Store URLs and tokens in Kubernetes Secrets
- **Use HMAC**: Enable HMAC signing for webhook verification
- **Filter events**: Use `when` to reduce noise and API calls
- **Transform payloads**: Reshape data to match your API schema
- **Monitor failures**: Track webhook delivery failures
- **Set timeouts**: Configure reasonable HTTP timeouts to avoid blocking
- **Test transformations**: Validate `gojq` expressions with sample data
