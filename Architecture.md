# Architecture

## Overview

Tekton Events Relay is a Kubernetes-native event processor that bridges Tekton Pipelines with external SCM platforms. It receives CloudEvents from Tekton, processes them through a configurable pipeline chain, and dispatches notifications to multiple SCM providers (GitHub, GitLab, Gitea, Azure DevOps, Bitbucket) and generic notifiers (Slack, Teams, Discord, PagerDuty, Datadog, Webhooks).

## System Architecture

### CloudEvents Flow

```mermaid
graph LR
    A[Tekton Pipelines] -->|CloudEvents| B[EventListener]
    B --> C[Relay HTTP Server]
    C --> D[Validator]
    D --> E[Event Filter]
    E --> F[Deduper]
    F --> G[Enricher]
    G --> H[Dispatcher]
    H --> I1[GitHub Handler]
    H --> I2[GitLab Handler]
    H --> I3[Gitea Handler]
    H --> I4[Azure DevOps Handler]
    H --> I5[Bitbucket Handler]
    H --> I6[Slack/Teams/etc]
    I1 --> J1[GitHub API]
    I2 --> J2[GitLab API]
    I3 --> J3[Gitea API]
    I4 --> J4[Azure DevOps API]
    I5 --> J5[Bitbucket API]
    I6 --> J6[Webhook APIs]
```

### Deployment Topology

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        subgraph "Tekton Pipelines Namespace"
            A[Tekton Controller]
            B[TaskRun]
            C[PipelineRun]
            D[CustomRun]
            E[EventListener]
        end
        
        subgraph "Relay Namespace"
            F[Relay Pod]
            G[ConfigMap]
            H[Secrets]
        end
        
        A ---|CloudEvents| E
        B ---|Events| A
        C ---|Events| A
        D ---|Events| A
        E ---|HTTP POST| F
        G ---|Config| F
        H ---|Credentials| F
    end
    
    F -->|HTTPS| I[GitHub]
    F -->|HTTPS| J[GitLab]
    F -->|HTTPS| K[Gitea]
    F -->|HTTPS| L[Azure DevOps]
    F -->|HTTPS| M[Bitbucket]
    F -->|HTTPS| N[Generic Webhooks]
```

## Core Design Patterns

### Pipeline Chain Pattern

The relay implements the **Chain of Responsibility** pattern for event processing. Each stage in the pipeline is a `Handler` that can process the event and pass it to the next handler in the chain.

**Location:** `/internal/pipeline/chain.go`

```go
type Handler interface {
    Handle(ctx context.Context, env *event.Envelope) error
    SetNext(h Handler)
}
```

**Key Characteristics:**
- **Composition over inheritance:** `BaseHandler` embeds the reference to the next link
- **Flexible chaining:** Handlers are chained at runtime using the `Build` function
- **Early termination:** Any handler can return an error to stop the chain
- **No-op termination:** The last handler in the chain has `next = nil`

**Pipeline Stages:**

1. **Validator** - Validates CloudEvents structure and required fields
2. **EventFilter** - Filters by event type (TaskRun, PipelineRun, CustomRun, EventListener)
3. **Deduper** - Eliminates duplicate events using an LRU cache
4. **Enricher** - Adds dashboard URLs and additional context
5. **Dispatcher** - Fan-out to all registered ActionHandlers

**Usage Example:**
```go
chain := pipeline.Build(
    NewValidator(),
    NewEventFilter(true, false, false, false, false),
    NewDeduper(100, nil),
    NewEnricher(""),
    NewDispatcher(registry, logger, metrics),
)

err := chain.Handle(context.Background(), envelope)
```

### ActionHandler Interface

The `ActionHandler` interface defines the contract for all notification handlers (SCM providers and generic notifiers).

**Location:** `/internal/notifier/notifier.go`

```go
type ActionHandler interface {
    // Name returns the provider identifier (github, gitlab, etc.)
    Name() string
    
    // Type returns the action type (commit_status, issue_comment, etc.)
    Type() ActionType
    
    // Handle processes the event. Returns nil if skipped 
    // (provider mismatch, missing fields).
    Handle(ctx context.Context, e domain.Event) error
}
```

**Action Types:**
- `commit_status` - Update commit status/checks
- `pr_comment` - Post pull request comments
- `issue_comment` - Post issue comments
- `label` - Apply labels to issues/PRs
- `discussion_comment` - Post discussion comments
- `check_run` - Create/update GitHub Check Runs
- `deployment_status` - Update deployment status

**Handler Self-Filtering:**
Each handler implements provider matching and required field validation:

```go
func (h *LabelHandler) Handle(ctx context.Context, e domain.Event) error {
    // Provider matching
    if e.Provider != h.name {
        return nil  // Skip silently
    }
    
    // Field validation
    if e.Repo.Owner == "" || e.Repo.Name == "" {
        return nil  // Skip if missing required fields
    }
    
    // State validation
    switch e.State {
    case domain.StateSuccess, domain.StateFailure:
        // Process
    default:
        return nil  // Skip unknown states
    }
    
    // Execute action
    return h.client.Do(ctx, "PUT", url, payload)
}
```

### Factory Pattern per Provider

Each SCM provider implements a **Factory Pattern** for creating action handlers based on configuration.

**Provider Structure:**
```
internal/notifier/scm/
├── github/
│   ├── client.go          # HTTP client with GitHub-specific logic
│   ├── status.go          # CommitStatus handler
│   ├── label.go           # Label handler
│   ├── comment.go         # Comment handler
│   └── check.go           # CheckRun handler
├── gitlab/
│   ├── client.go
│   ├── status.go
│   ├── label.go
│   └── note.go            # Comment handler (GitLab calls them "notes")
├── gitea/
│   ├── client.go
│   ├── status.go
│   ├── label.go
│   └── comment.go
├── azuredevops/
│   ├── client.go
│   ├── status.go
│   └── thread.go          # Comment handler
└── bitbucket/
    ├── client.go
    ├── status.go
    └── comment.go
```

**Factory Construction Pattern:**

Each provider exposes factory functions that construct handlers from configuration:

```go
// Example: GitLab Label Handler Factory
func NewLabelHandler(cfg LabelConfig) notifier.ActionHandler {
    return &LabelHandler{
        client:       NewClient(cfg.Token, cfg.BaseURL, cfg.InsecureSkipVerify, false),
        name:         cfg.Name,
        successLabel: cfg.SuccessLabel,
        failureLabel: cfg.FailureLabel,
    }
}
```

**Handler Registration:**

At startup, the configuration loader iterates through each provider's actions and registers the corresponding handlers:

```go
for _, action := range githubInstance.Actions {
    if !action.Enabled {
        continue
    }
    
    var handler notifier.ActionHandler
    switch action.Type {
    case config.ActionTypeCommitStatus:
        handler = github.NewStatusHandler(...)
    case config.ActionTypeLabel:
        handler = github.NewLabelHandler(...)
    case config.ActionTypePRComment:
        handler = github.NewCommentHandler(...)
    }
    
    // Apply filters
    if action.Filter != nil {
        handler = notifier.NewFilteredHandler(handler, action.Filter)
    }
    
    // Apply CEL conditions
    if action.When != "" {
        handler = notifier.NewConditionalHandler(handler, action.When, celEnv)
    }
    
    registry.Register(handler)
}
```

### Dispatcher Fan-Out

The `Dispatcher` implements **concurrent fan-out** to all registered handlers.

**Location:** `/internal/pipeline/dispatcher.go`

**Key Features:**
- **Parallel execution:** All handlers run concurrently using `errgroup`
- **Error aggregation:** Collects all errors and returns a multi-error
- **Provider filtering:** Handlers self-filter by provider and required fields
- **Observability:** Tracks handler count, success/failure, and execution time
- **Graceful degradation:** One handler failure doesn't block others

**Concurrency Model:**
```go
func (d *Dispatcher) Handle(ctx context.Context, env *event.Envelope) error {
    handlers := d.registry.All()
    
    g, gctx := errgroup.WithContext(ctx)
    
    for _, h := range handlers {
        h := h  // Capture loop variable
        g.Go(func() error {
            return h.Handle(gctx, env.Report)
        })
    }
    
    return g.Wait()  // Wait for all handlers to complete
}
```

## Event Processing Pipeline

### Stage 1: Validation

**Purpose:** Validates CloudEvents structure and decodes Tekton resource payloads.

**Decoder Pattern:**
- `TaskRunDecoder` - Extracts metadata from TaskRun CloudEvents
- `PipelineRunDecoder` - Extracts metadata from PipelineRun CloudEvents
- `CustomRunDecoder` - Extracts metadata from CustomRun CloudEvents
- `EventListenerDecoder` - Extracts metadata from EventListener CloudEvents

**Validation Checks:**
- CloudEvent ID, Type, Source presence
- JSON payload structure
- Required annotations (provider, repo owner/name, commit SHA)
- State mapping (succeeded → success, failed → failure)

### Stage 2: Event Filter

**Purpose:** Filters events by type based on global configuration.

**Configuration:**
```yaml
filter:
  allow_taskrun: true
  allow_pipelinerun: true
  allow_customrun: false
  allow_eventlistener: false
  ignore_unknown: true
```

**Behavior:**
- Drops disallowed event types
- Optionally logs or rejects unknown event types

### Stage 3: Deduplication

**Purpose:** Prevents duplicate processing of the same event.

**Implementation:**
- **LRU Cache:** Uses `hashicorp/golang-lru` for bounded memory usage
- **Event ID hashing:** Deduplicates by CloudEvent ID
- **TTL-based expiry:** Old entries automatically evicted

**Configuration:**
```yaml
dedupe_size: 1000  # Cache capacity
```

### Stage 4: Enrichment

**Purpose:** Adds additional context to events before dispatch.

**Enrichments:**
- **Dashboard URL:** Links to Tekton Dashboard for TaskRun/PipelineRun
- **Custom labels:** Adds configured labels to events
- **Metadata normalization:** Ensures consistent field presence

**Configuration:**
```yaml
dashboard_url: "https://tekton.example.com"
```

### Stage 5: Dispatch

**Purpose:** Fan-out to all registered ActionHandlers.

**Flow:**
1. Retrieve all registered handlers from the registry
2. Launch concurrent goroutines for each handler
3. Each handler self-filters by provider and action type
4. Collect errors from failed handlers
5. Aggregate metrics (handler count, success/failure, latency)

**Error Handling:**
- **Partial failures:** Continue processing even if some handlers fail
- **Error aggregation:** Return a multi-error with all failures
- **Observability:** Log each handler's result with structured logging

## Supported SCM Providers

### GitHub
- **Actions:** commit_status, pr_comment, issue_comment, label, check_run, deployment_status, discussion_comment
- **Authentication:** Token (PAT) or GitHub App (App ID + Installation ID + Private Key)
- **API:** REST API v3 + GraphQL (for discussions)

### GitLab
- **Actions:** commit_status, note (comments), label
- **Authentication:** Token (Personal Access Token or Project Token)
- **API:** REST API v4

### Gitea
- **Actions:** commit_status, comment, label
- **Authentication:** Token
- **API:** REST API v1

### Azure DevOps
- **Actions:** commit_status, thread (comments)
- **Authentication:** Token (Personal Access Token)
- **API:** REST API 7.0

### Bitbucket
- **Actions:** commit_status, comment
- **Authentication:** Token (App Password or OAuth)
- **Variants:** Cloud and Server (self-hosted)
- **API:** REST API 2.0 (Cloud), REST API 1.0 (Server)

## Configuration Structure

### Top-Level Structure
```yaml
server:
  addr: ":8080"
  metrics_addr: ":9090"
  rate_limit:
    enabled: true
    requests_per_second: 100
    burst: 200

filter:
  allow_taskrun: true
  allow_pipelinerun: true
  allow_customrun: false
  allow_eventlistener: false

dedupe_size: 1000

scm:
  github: [...]
  gitlab: [...]
  gitea: [...]
  azuredevops: [...]
  bitbucket: [...]

notifiers:
  slack: [...]
  teams: [...]
  discord: [...]
  webhook: [...]
```

### SCM Instance Structure
```yaml
scm:
  github:
    - name: "github-main"
      enabled: true
      base_url: "https://api.github.com"
      auth:
        secret_file: "/secrets/github-token"
      actions:
        - name: "commit-status"
          type: commit_status
          enabled: true
          when: "event.state == 'success' || event.state == 'failure'"
          filter:
            tasks:
              allow: ["build", "test"]
        - name: "pr-comment"
          type: pr_comment
          enabled: true
          template: |
            ## Pipeline {{ .PipelineName }} {{ .State }}
            
            **Task:** {{ .TaskName }}
            **Commit:** {{ .CommitSHA }}
```

### Action-Level Filtering

Each action supports fine-grained filtering using **allow/deny lists**:

```yaml
filter:
  tasks:
    allow: ["build", "test", "deploy"]
    deny: ["cleanup"]
  pipelines:
    allow: ["ci-pipeline"]
  custom_runs:
    deny: ["experimental-*"]
  event_listeners:
    allow: ["prod-listener"]
```

**Evaluation Logic:**
1. If `allow` is specified and non-empty, the value must match one of the allowed patterns
2. If `deny` is specified and non-empty, the value must NOT match any denied patterns
3. Patterns support glob matching (`*`, `?`)
4. Deny takes precedence over allow

### Conditional Execution (CEL)

Each action supports **CEL (Common Expression Language)** conditions via the `when` field:

```yaml
when: |
  event.state == 'failure' && 
  event.namespace == 'production' &&
  event.task_name.startsWith('critical-')
```

**Available Variables:**
- `event.state` - success, failure, pending, running
- `event.namespace` - Kubernetes namespace
- `event.task_name` - TaskRun name
- `event.pipeline_name` - PipelineRun name
- `event.provider` - SCM provider (github, gitlab, etc.)
- `event.repo.owner` - Repository owner
- `event.repo.name` - Repository name

## Observability

### Metrics
- **Prometheus metrics** exposed on `/metrics`
- **Pipeline stage metrics:** duration and counter per stage
- **Handler metrics:** execution count, success/failure, latency
- **HTTP metrics:** request count, duration, status codes

### Tracing
- **OpenTelemetry integration** for distributed tracing
- **Span creation:** Each pipeline stage creates a span
- **Context propagation:** CloudEvent trace context extracted and propagated

### Logging
- **Structured logging** using `zap`
- **Log levels:** debug, info, warn, error
- **Contextual fields:** CloudEvent ID, handler name, provider, action type

## Security Considerations

### Secrets Management
- **External secrets:** Tokens stored in Kubernetes Secrets or files
- **No inline secrets:** Configuration files contain secret references, not values
- **Secret rotation:** Supports dynamic secret reloading (future)

### Rate Limiting
- **Global rate limiting:** Protects the relay from DoS
- **Per-provider rate limiting:** Respects SCM API rate limits
- **Backoff and retry:** Exponential backoff for transient failures

### Input Validation
- **CloudEvents validation:** Strict schema validation
- **Comment body validation:** Length limits, sanitization
- **Label validation:** Name format validation per provider

### TLS/HTTPS
- **TLS verification:** Enforced by default for all SCM API calls
- **InsecureSkipVerify:** Optional flag for self-signed certificates (not recommended)

## Deployment Model

### Kubernetes Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tekton-events-relay
  namespace: tekton-pipelines
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tekton-events-relay
  template:
    metadata:
      labels:
        app: tekton-events-relay
    spec:
      containers:
      - name: relay
        image: ghcr.io/fabioluciano/tekton-events-relay:latest
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 9090
          name: metrics
        volumeMounts:
        - name: config
          mountPath: /config
        - name: secrets
          mountPath: /secrets
        env:
        - name: CONFIG_FILE
          value: /config/config.yaml
      volumes:
      - name: config
        configMap:
          name: tekton-events-relay-config
      - name: secrets
        secret:
          secretName: tekton-events-relay-secrets
```

### Tekton EventListener Integration
```yaml
apiVersion: triggers.tekton.dev/v1beta1
kind: EventListener
metadata:
  name: tekton-events
  namespace: tekton-pipelines
spec:
  serviceAccountName: tekton-triggers-sa
  triggers:
    - name: relay-trigger
      interceptors:
        - cel:
            filter: "header.match('Ce-Type', 'dev.tekton.event.*')"
      bindings:
        - ref: relay-binding
      template:
        ref: relay-template
---
apiVersion: triggers.tekton.dev/v1beta1
kind: TriggerTemplate
metadata:
  name: relay-template
spec:
  resourcetemplates:
    - apiVersion: v1
      kind: Event
      metadata:
        name: relay-event
      involvedObject:
        apiVersion: tekton.dev/v1
        kind: TaskRun
      action: Forward
      reason: CloudEvent
```

## Extension Points

### Custom Decoders
Add support for new Tekton resource types by implementing the `Decoder` interface:

```go
type Decoder interface {
    Decode(rawEvent event.RawEvent) (*event.Envelope, error)
}
```

### Custom ActionHandlers
Add support for new SCM providers or notification channels by implementing `ActionHandler`:

```go
type MyCustomHandler struct {
    client *http.Client
}

func (h *MyCustomHandler) Name() string { return "my-provider" }
func (h *MyCustomHandler) Type() notifier.ActionType { return notifier.ActionCommitStatus }
func (h *MyCustomHandler) Handle(ctx context.Context, e domain.Event) error {
    // Implementation
}
```

### Custom Pipeline Stages
Insert new processing stages by implementing `pipeline.Handler`:

```go
type MyCustomStage struct {
    pipeline.BaseHandler
}

func (s *MyCustomStage) Handle(ctx context.Context, env *event.Envelope) error {
    // Custom processing
    return s.Next(ctx, env)
}
```

## Future Enhancements

### Planned Features
- **Event accumulation (F3):** Aggregate TaskRun events into PipelineRun summaries
- **Webhook delivery:** Expose webhooks for generic HTTP POST notifications
- **Retry queue:** Dead-letter queue for failed notifications
- **Dynamic configuration reload:** Hot-reload configuration without restart
- **Multi-cluster support:** Fan-out events across multiple Kubernetes clusters
- **GraphQL API:** Query historical events and handler status

### Experimental Features
- **AI-powered summaries:** Generate natural language summaries using LLMs
- **Anomaly detection:** ML-based detection of unusual pipeline patterns
- **Policy enforcement:** OPA-based policy engine for conditional routing
