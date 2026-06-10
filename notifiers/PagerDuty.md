# PagerDuty Notifier

The PagerDuty notifier creates incidents and alerts for pipeline failures, integrating Tekton events with your on-call incident management workflow.

## When to Use

- Alert on-call engineers about production pipeline failures
- Escalate critical deployment issues automatically
- Track incident resolution for failed pipelines
- Integrate CI/CD failures into incident response workflows

## Configuration

```yaml
notifiers:
  pagerduty:
    - name: production-alerts
      enabled: true
      auth:
        integration_key_file: /secrets/pagerduty/integration-key
        integration_key_key: integration_key  # optional, defaults to "integration_key"
      severity: critical
      when: ".State == \"failure\" && .Namespace == \"production\""
    
    - name: staging-warnings
      enabled: true
      auth:
        integration_key_file: /secrets/pagerduty/staging-key
      severity: warning
      when: ".State == \"failure\" && .Namespace == \"staging\""
```

### Required Fields

- `name` — Unique identifier for this notifier instance
- `enabled` — Set to `true` to activate
- `auth.integration_key_file` — Path to Kubernetes Secret file containing the PagerDuty Events API v2 integration key
- `when` — CEL expression to filter events (typically filter to failures only)

### Optional Fields

- `auth.integration_key_key` — Secret key name (default: `integration_key`)
- `severity` — Alert severity level: `critical`, `error`, `warning`, `info` (default: `error`)

## Template Variables

PagerDuty events are auto-generated from the Event object. The incident will include:

| Variable | Type | Description | PagerDuty Field |
|----------|------|-------------|-----------------|
| `.State` | string | Execution state | `custom_details.state` |
| `.RunName` | string | TaskRun or PipelineRun name | `summary` (partial) |
| `.RunID` | string | Unique identifier | `dedup_key` |
| `.Namespace` | string | Kubernetes namespace | `custom_details.namespace` |
| `.TaskName` | string | Referenced Task spec name | `custom_details.task_name` |
| `.PipelineName` | string | Referenced Pipeline spec name | `summary` (partial) |
| `.PipelineTaskName` | string | Task name within Pipeline | `custom_details.pipeline_task` |
| `.Context` | string | Check name | `custom_details.context` |
| `.Description` | string | Human-readable status message | `summary` |
| `.TargetURL` | string | Link to Tekton Dashboard | `links[].href` |
| `.CommitSHA` | string | Git commit SHA | `custom_details.commit_sha` |
| `.Repo.Owner` | string | Repository owner | `custom_details.repo_owner` |
| `.Repo.Name` | string | Repository name | `custom_details.repo_name` |
| `.PRNumber` | *int | Pull request number | `custom_details.pr_number` |
| `.Results` | []Result | Task/Pipeline results | `custom_details.results` |
| `.StartedAt` | time.Time | Execution start time | `custom_details.started_at` |
| `.FinishedAt` | time.Time | Execution completion time | `timestamp` |

## Advanced Usage

### CEL Filtering

The `when` field uses [CEL (Common Expression Language)](https://github.com/google/cel-spec) to conditionally create incidents:

```yaml
# Only create incidents for failures
when: ".State == \"failure\""

# Production failures only
when: ".State == \"failure\" && .Namespace == \"production\""

# Critical pipelines in production
when: ".State == \"failure\" && .Namespace == \"production\" && .PipelineName.startsWith(\"deploy-\")"

# Failures with specific error conditions
when: ".State == \"failure\" && .Description.contains(\"timeout\")"
```

### Severity Levels

Configure different severity levels based on context:

```yaml
notifiers:
  pagerduty:
    # Critical production failures
    - name: prod-critical
      enabled: true
      auth:
        integration_key_file: /secrets/pagerduty/prod-key
      severity: critical
      when: ".State == \"failure\" && .Namespace == \"production\" && .PipelineName == \"deploy-prod\""
    
    # Non-critical production failures
    - name: prod-error
      enabled: true
      auth:
        integration_key_file: /secrets/pagerduty/prod-key
      severity: error
      when: ".State == \"failure\" && .Namespace == \"production\" && .PipelineName != \"deploy-prod\""
    
    # Staging failures (low priority)
    - name: staging-warning
      enabled: true
      auth:
        integration_key_file: /secrets/pagerduty/staging-key
      severity: warning
      when: ".State == \"failure\" && .Namespace == \"staging\""
```

### Deduplication

PagerDuty automatically deduplicates incidents using the `.RunID` field as the `dedup_key`. If the same run triggers multiple events (e.g., retry, update), they will be grouped into a single incident.

### Auto-Resolution

When a pipeline transitions from `failure` to `success` (e.g., after a retry), the PagerDuty notifier can send a `resolve` event to close the incident. Configure a success condition:

```yaml
notifiers:
  pagerduty:
    - name: production-lifecycle
      enabled: true
      auth:
        integration_key_file: /secrets/pagerduty/prod-key
      severity: critical
      # Trigger on both failure and success for the same run
      when: ".Namespace == \"production\" && (.State == \"failure\" || .State == \"success\")"
```

### Environment-Specific Routing

Route alerts to different PagerDuty services based on namespace or pipeline:

```yaml
notifiers:
  pagerduty:
    - name: prod-backend-team
      enabled: true
      auth:
        integration_key_file: /secrets/pagerduty/backend-key
      when: ".State == \"failure\" && .Namespace == \"production\" && .PipelineName.startsWith(\"backend-\")"
    
    - name: prod-frontend-team
      enabled: true
      auth:
        integration_key_file: /secrets/pagerduty/frontend-key
      when: ".State == \"failure\" && .Namespace == \"production\" && .PipelineName.startsWith(\"frontend-\")"
```

## Secret Management

The `auth.integration_key_file` should point to a mounted Kubernetes Secret containing a PagerDuty Events API v2 integration key:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: pagerduty-integration
  namespace: tekton-pipelines
type: Opaque
stringData:
  integration_key: "YOUR_INTEGRATION_KEY_HERE"
```

Mount in the relay deployment:

```yaml
volumeMounts:
  - name: pagerduty-secret
    mountPath: /secrets/pagerduty
    readOnly: true
volumes:
  - name: pagerduty-secret
    secret:
      secretName: pagerduty-integration
```

## Integration Key Setup

1. In PagerDuty, navigate to **Services** → select your service
2. Go to the **Integrations** tab
3. Click **Add Integration** → select **Events API V2**
4. Copy the **Integration Key**
5. Store the key in a Kubernetes Secret as shown above

## Event Payload Structure

The notifier sends Events API v2 payloads in this format:

```json
{
  "routing_key": "<integration_key>",
  "event_action": "trigger",
  "dedup_key": "<run_id>",
  "payload": {
    "summary": "<pipeline_name>: <description>",
    "source": "tekton-events-relay",
    "severity": "<configured_severity>",
    "timestamp": "<finished_at_iso8601>",
    "custom_details": {
      "state": "<state>",
      "namespace": "<namespace>",
      "pipeline_name": "<pipeline_name>",
      "run_name": "<run_name>",
      "commit_sha": "<commit_sha>",
      "repo_owner": "<repo.owner>",
      "repo_name": "<repo.name>",
      "pr_number": <pr_number>,
      "results": [{"name": "...", "value": "..."}]
    }
  },
  "links": [{
    "href": "<target_url>",
    "text": "View in Tekton Dashboard"
  }]
}
```

## Best Practices

- **Filter to failures only**: Avoid creating incidents for successful runs
- **Use appropriate severity**: Reserve `critical` for production outages
- **Namespace-based routing**: Send production and staging alerts to different services
- **Deduplication**: Leverage automatic deduplication via `dedup_key`
- **Auto-resolution**: Configure success notifications to close incidents automatically
- **Test integration**: Use a test service to validate configuration before production
