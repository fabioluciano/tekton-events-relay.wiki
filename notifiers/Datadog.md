# Datadog Notifier

The Datadog notifier sends pipeline and task execution events to Datadog as custom metrics and events, enabling observability, alerting, and dashboarding of your Tekton workflows.

## When to Use

- Track pipeline success/failure rates in Datadog dashboards
- Create monitors and alerts based on pipeline metrics
- Correlate CI/CD events with application performance data
- Analyze pipeline trends and performance over time
- Integrate Tekton metrics into existing Datadog observability stack

## Configuration

```yaml
notifiers:
  datadog:
    - name: pipeline-metrics
      enabled: true
      auth:
        api_key_file: /secrets/datadog/api-key
        api_key_key: api_key  # optional, defaults to "api_key"
      site: datadoghq.com
      tags:
        - "service:tekton-pipelines"
        - "env:production"
      when: ".State == \"success\" || .State == \"failure\""
    
    - name: staging-metrics
      enabled: true
      auth:
        api_key_file: /secrets/datadog/api-key
      site: datadoghq.com
      tags:
        - "service:tekton-pipelines"
        - "env:staging"
      when: ".Namespace == \"staging\""
```

### Required Fields

- `name` — Unique identifier for this notifier instance
- `enabled` — Set to `true` to activate
- `auth.api_key_file` — Path to Kubernetes Secret file containing the Datadog API key
- `when` — CEL expression to filter events

### Optional Fields

- `auth.api_key_key` — Secret key name (default: `api_key`)
- `site` — Datadog site (default: `datadoghq.com`). Other options: `datadoghq.eu`, `us3.datadoghq.com`, `us5.datadoghq.com`, `ddog-gov.com`
- `tags` — List of tags to attach to all events (e.g., `["env:prod", "team:platform"]`)

## Template Variables

Datadog events are auto-generated from the Event object. Tags are dynamically created from:

| Variable | Type | Description | Datadog Tag/Field |
|----------|------|-------------|-------------------|
| `.State` | string | Execution state | `state:<value>`, `alert_type` |
| `.RunName` | string | TaskRun or PipelineRun name | `title` (partial) |
| `.RunID` | string | Unique identifier | `aggregation_key` |
| `.Namespace` | string | Kubernetes namespace | `namespace:<value>` |
| `.TaskName` | string | Referenced Task spec name | `task:<value>` |
| `.PipelineName` | string | Referenced Pipeline spec name | `pipeline:<value>`, `title` |
| `.PipelineTaskName` | string | Task name within Pipeline | `pipeline_task:<value>` |
| `.Context` | string | Check name | `context:<value>` |
| `.Description` | string | Human-readable status | `text` |
| `.TargetURL` | string | Link to Tekton Dashboard | Included in event text |
| `.CommitSHA` | string | Git commit SHA | `commit:<value>` |
| `.Repo.Owner` | string | Repository owner | `repo_owner:<value>` |
| `.Repo.Name` | string | Repository name | `repo:<value>` |
| `.PRNumber` | *int | Pull request number | `pr:<value>` |
| `.Results` | []Result | Task/Pipeline results | Included in event text |
| `.StartedAt` | time.Time | Execution start time | Custom metric metadata |
| `.FinishedAt` | time.Time | Execution completion time | `timestamp` |

## Advanced Usage

### CEL Filtering

The `when` field uses [CEL (Common Expression Language)](https://github.com/google/cel-spec) to conditionally send events:

```yaml
# Track all completions (success and failure)
when: ".State == \"success\" || .State == \"failure\""

# Production pipelines only
when: ".Namespace == \"production\""

# Specific pipeline failures
when: ".State == \"failure\" && .PipelineName == \"deploy-prod\""

# Long-running pipelines (> 5 minutes)
when: ".FinishedAt.Sub(.StartedAt).Minutes() > 5"
```

### Automatic Tags

The notifier automatically generates Datadog tags from Event fields:

- `state:<state>` — Pipeline state (success, failure, etc.)
- `namespace:<namespace>` — Kubernetes namespace
- `pipeline:<pipeline_name>` — Pipeline name
- `task:<task_name>` — Task name (for TaskRun events)
- `pipeline_task:<pipeline_task_name>` — Task within pipeline
- `repo:<repo_name>` — Repository name
- `repo_owner:<owner>` — Repository owner
- `commit:<commit_sha>` — Git commit (first 8 chars)
- `pr:<pr_number>` — Pull request number

### Custom Tags

Add static tags in the configuration:

```yaml
notifiers:
  datadog:
    - name: prod-metrics
      enabled: true
      auth:
        api_key_file: /secrets/datadog/api-key
      site: datadoghq.com
      tags:
        - "env:production"
        - "service:tekton-pipelines"
        - "team:platform"
        - "region:us-east-1"
      when: ".Namespace == \"production\""
```

### Metrics and Events

The Datadog notifier sends:

1. **Events**: Timeline events visible in Datadog's event stream
   - Title: `Pipeline <name>: <state>`
   - Alert type: `success`, `error`, `warning`, `info` (based on state)
   - Tags: Auto-generated + custom tags

2. **Metrics** (optional, if enabled in implementation):
   - `tekton.pipeline.run.count` — Counter of pipeline executions
   - `tekton.pipeline.run.duration` — Duration in seconds
   - `tekton.task.run.count` — Counter of task executions
   - Tags: Same as events

### Environment-Based Routing

Send different environments to different Datadog configurations:

```yaml
notifiers:
  datadog:
    - name: production
      enabled: true
      auth:
        api_key_file: /secrets/datadog/prod-key
      site: datadoghq.com
      tags: ["env:production"]
      when: ".Namespace == \"production\""
    
    - name: staging
      enabled: true
      auth:
        api_key_file: /secrets/datadog/staging-key
      site: datadoghq.com
      tags: ["env:staging"]
      when: ".Namespace == \"staging\""
```

### Failure Tracking

Focus on failure metrics for alerting:

```yaml
notifiers:
  datadog:
    - name: failure-tracking
      enabled: true
      auth:
        api_key_file: /secrets/datadog/api-key
      site: datadoghq.com
      tags:
        - "alert:pipeline-failure"
        - "severity:high"
      when: ".State == \"failure\""
```

## Secret Management

The `auth.api_key_file` should point to a mounted Kubernetes Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: datadog-api-key
  namespace: tekton-pipelines
type: Opaque
stringData:
  api_key: "YOUR_DATADOG_API_KEY_HERE"
```

Mount in the relay deployment:

```yaml
volumeMounts:
  - name: datadog-secret
    mountPath: /secrets/datadog
    readOnly: true
volumes:
  - name: datadog-secret
    secret:
      secretName: datadog-api-key
```

## Datadog Dashboards

Use the auto-generated tags to build dashboards:

### Success Rate Widget

```
sum:tekton.pipeline.run.count{state:success}
/ sum:tekton.pipeline.run.count{*}
```

### Failure Count by Pipeline

```
sum:tekton.pipeline.run.count{state:failure} by {pipeline}
```

### Average Pipeline Duration

```
avg:tekton.pipeline.run.duration{*} by {pipeline}
```

## Datadog Monitors

Create monitors to alert on pipeline failures:

### Example: Production Pipeline Failures

- **Metric**: `sum:tekton.pipeline.run.count{state:failure,env:production}`
- **Alert condition**: `> 0` over the last 5 minutes
- **Message**: `Pipeline failure detected in production: {{pipeline.name}}`

### Example: High Failure Rate

- **Metric**: `sum:tekton.pipeline.run.count{state:failure} / sum:tekton.pipeline.run.count{*}`
- **Alert condition**: `> 0.2` (20% failure rate)
- **Message**: `Pipeline failure rate above 20%`

## Event Payload Structure

The notifier sends events via the Datadog Events API:

```json
{
  "title": "<pipeline_name>: <state>",
  "text": "<description>\n\n[View Dashboard](<target_url>)",
  "alert_type": "<success|error|warning|info>",
  "aggregation_key": "<run_id>",
  "tags": [
    "state:<state>",
    "namespace:<namespace>",
    "pipeline:<pipeline_name>",
    ...custom tags...
  ],
  "timestamp": <finished_at_unix>
}
```

## Best Practices

- **Filter strategically**: Only send completed runs (success/failure) to avoid noise
- **Use consistent tags**: Standardize tag naming across your organization
- **Monitor failure rates**: Set up alerts for unusual failure patterns
- **Dashboard everything**: Track success rate, duration, and throughput
- **Correlate with APM**: Use tags to link pipeline events with application traces
- **Test in staging**: Validate configuration before enabling in production
