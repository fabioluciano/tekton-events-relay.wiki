# CEL Expressions in Tekton Events Relay

## What is CEL?

**CEL** (Common Expression Language) is a simple, safe, and efficient expression language developed by Google. It's commonly used in policy engines, event filters, and configuration systems because it:

- Evaluates expressions safely without arbitrary code execution
- Supports logical operations, comparisons, and helper functions
- Is easy to read and write for non-programmers
- Integrates seamlessly with event-driven systems

In **Tekton Events Relay**, CEL expressions enable you to filter and route events based on properties like resource type, pipeline state, repository information, and more.

## Available Event Fields

When writing CEL expressions in Tekton Events Relay, you have access to the `event` object with the following fields:

### Core Event Properties

| Field | Type | Description |
|-------|------|-------------|
| `event.Resource` | string | Type of resource: `"pipelinerun"`, `"taskrun"`, or `"customrun"` |
| `event.State` | string | Event state: `"success"`, `"failure"`, `"timeout"`, `"pending"`, or `"unknown"` |
| `event.RunName` | string | Name of the run (PipelineRun, TaskRun, or CustomRun) |
| `event.RunID` | string | Unique identifier for the run |
| `event.Namespace` | string | Kubernetes namespace where the run is executing |
| `event.Context` | string | Additional context information about the event |
| `event.Description` | string | Human-readable description of the event |
| `event.CommitSHA` | string | Git commit SHA associated with the event |
| `event.Provider` | string | SCM provider: `"github"`, `"gitlab"`, `"gitea"`, `"bitbucket"`, `"azure"`, etc. |

### Task/Pipeline Properties

| Field | Type | Description |
|-------|------|-------------|
| `event.TaskName` | string | Name of the Task being executed |
| `event.PipelineName` | string | Name of the Pipeline |
| `event.EventListenerName` | string | Name of the EventListener that received this event |
| `event.IsFinally` | boolean | Whether this is a finally task (runs after pipeline completion) |

### Repository Properties

Accessible via the `event.Repo` nested object:

| Field | Type | Description |
|-------|------|-------------|
| `event.Repo.Owner` | string | Repository owner/organization |
| `event.Repo.Name` | string | Repository name |
| `event.Repo.ID` | string | Repository ID (platform-specific) |
| `event.Repo.Workspace` | string | Workspace or team name (Bitbucket) |
| `event.Repo.Project` | string | Project identifier (Azure DevOps, GitLab) |
| `event.Repo.Org` | string | Organization name (GitHub) |

### Change/PR/Issue Properties

| Field | Type | Description |
|-------|------|-------------|
| `event.PRNumber` | integer | Pull Request/Merge Request number (0 if not a PR event) |
| `event.IssueNumber` | integer | Issue number (0 if not an issue event) |

## CEL Operators

CEL supports standard comparison and logical operators:

| Operator | Usage | Example |
|----------|-------|---------|
| `==` | Equality | `event.State == "success"` |
| `!=` | Inequality | `event.Namespace != "test"` |
| `&&` | Logical AND | `event.State == "failure" && event.Resource == "pipelinerun"` |
| `\|\|` | Logical OR | `event.Provider == "github" \|\| event.Provider == "gitlab"` |
| `in` | Membership test | `event.State in ["success", "failure"]` |
| `!` | Logical NOT | `!event.IsFinally` |
| `>`, `<`, `>=`, `<=` | Comparisons | `event.PRNumber > 0` |

## CEL Helper Functions

### stateIn()

A custom helper function that simplifies checking multiple states:

```cel
stateIn("success", "failure")
```

This is equivalent to:

```cel
event.State in ["success", "failure"]
```

## Examples

### 1. Filter by Resource Type

Only process TaskRuns:

```cel
event.Resource == "taskrun"
```

Only process PipelineRuns:

```cel
event.Resource == "pipelinerun"
```

### 2. Exclude Finally Tasks

Skip events from finally tasks:

```cel
!event.IsFinally
```

### 3. Only Process Failures

Route failed events to alerting:

```cel
event.State == "failure"
```

### 4. Only Process Pull Requests

Trigger only on PR-related events:

```cel
event.PRNumber != 0
```

### 5. Success or Failure States

Process both successful and failed runs:

```cel
stateIn("success", "failure")
```

Equivalent to:

```cel
event.State in ["success", "failure"]
```

### 6. Namespace Filtering

Only process events from production namespace:

```cel
event.Namespace == "production"
```

### 7. GitHub-Only Events

Route GitHub events differently:

```cel
event.Provider == "github"
```

### 8. Specific Pipeline

Only process runs from the deploy pipeline:

```cel
event.PipelineName == "deploy"
```

### 9. Combine Multiple Conditions

Process only failed TaskRuns in production:

```cel
event.Resource == "taskrun" && event.State == "failure" && event.Namespace == "production"
```

### 10. Repository Owner Filter

Only process events from specific organizations:

```cel
event.Repo.Owner == "my-org"
```

### 11. PR from Main Branch Repository

Combined check for PR events with specific repo:

```cel
event.PRNumber > 0 && event.Repo.Name == "infra" && event.Provider == "github"
```

### 12. Exclude Specific Task

Skip events from cleanup tasks:

```cel
event.TaskName != "cleanup"
```

### 13. Multiple Providers

Accept events from GitHub or GitLab:

```cel
event.Provider == "github" || event.Provider == "gitlab"
```

### 14. Issue or PR Events

Process any code change event (PR or Issue):

```cel
event.PRNumber != 0 || event.IssueNumber != 0
```

### 15. Commit-Based Filtering

Only process specific commits:

```cel
event.CommitSHA == "abc123def456"
```

## Best Practices

1. **Be Specific**: Use precise conditions to avoid unexpected event routing
   ```cel
   // Good: Clear and specific
   event.Resource == "pipelinerun" && event.Namespace == "production"
   
   // Avoid: Too broad
   event.State != "unknown"
   ```

2. **Use Helper Functions**: Prefer `stateIn()` for readability when checking multiple states
   ```cel
   // Good: Clear intent
   stateIn("success", "failure")
   
   // Less clear
   event.State in ["success", "failure"]
   ```

3. **Combine with Logical Operators**: Chain conditions logically
   ```cel
   // Good: Clear precedence
   (event.State == "failure" && event.Resource == "taskrun") || event.IsFinally
   
   // Harder to follow
   event.State == "failure" && event.Resource == "taskrun" || event.IsFinally
   ```

4. **Document Complex Filters**: Add comments explaining non-obvious conditions
   ```cel
   // Production PipelineRuns excluding finally tasks
   event.Namespace == "production" && event.Resource == "pipelinerun" && !event.IsFinally
   ```

## Integration Points

CEL expressions can be used in:

- **EventListener Interceptors**: Filter events before triggering Tekton runs
- **Event Routing Rules**: Direct events to different notification channels
- **Conditional Pipelines**: Gate pipeline execution based on event properties
- **Notification Filters**: Decide which events generate alerts or messages

## References

- [CEL Specification](https://github.com/google/cel-spec)
- [CEL Go Implementation](https://github.com/google/cel-go)
