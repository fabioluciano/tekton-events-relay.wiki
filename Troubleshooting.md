# Troubleshooting Guide

This guide covers common issues encountered when running tekton-events-relay and how to resolve them.

## 1. No Events Received

**Symptoms:** The relay is running but no events are being processed or forwarded.

**Root Causes & Solutions:**

### Check Tekton Cloud Events Configuration
Ensure your Tekton instance is configured to send cloud events to the relay:

```yaml
# In your Tekton cluster, verify results.taskrun-format and results.pipelinerun-format
kubectl get configmap -n tekton-pipelines config-defaults -o yaml
```

The `cloud-events-sink` must point to your relay service:
```yaml
results:
  taskrun-format: "cloud-events"
  pipelinerun-format: "cloud-events"
cloud-events-sink: "http://tekton-events-relay.tekton-events-relay:8080"
```

### Review Relay Logs
```bash
# Check for connection errors or event processing issues
kubectl logs -n tekton-events-relay -l app=tekton-events-relay --tail=100

# Follow logs in real-time
kubectl logs -n tekton-events-relay -l app=tekton-events-relay -f

# Check for errors or warnings specifically
kubectl logs -n tekton-events-relay -l app=tekton-events-relay | grep -i "error\|warn"
```

### Verify Network Connectivity
```bash
# Test connectivity from Tekton to relay
kubectl run -it --rm debug --image=curlimages/curl --restart=Never -- \
  curl -v http://tekton-events-relay.tekton-events-relay:8080/health

# Check if the relay service is accessible
kubectl get svc -n tekton-events-relay
```

---

## 2. SCM API Errors (401/403/404)

**Symptoms:** Events fail with authentication or permission errors when posting to SCM (GitHub, GitLab, Bitbucket, Azure DevOps, Gitea).

**Error Patterns:**
- `401 Unauthorized` — Invalid or expired token
- `403 Forbidden` — Token lacks required permissions/scopes
- `404 Not Found` — Repository or resource doesn't exist

### Token & Authentication Issues

**GitHub:**
```bash
# Verify token is valid
curl -H "Authorization: token YOUR_TOKEN" https://api.github.com/user

# Check token scopes (requires reading token details from GitHub UI)
# Required scopes: repo, workflow, or read:repo_hook
```

**GitLab:**
```bash
# Verify token
curl --header "PRIVATE-TOKEN: YOUR_TOKEN" https://gitlab.com/api/v4/user
```

**Bitbucket Cloud:**
```bash
# Verify credentials (uses base64 encoded username:app_password)
curl -u username:app_password https://api.bitbucket.org/2.0/user
```

**Azure DevOps:**
```bash
# Verify PAT token (uses base64 encoding)
curl -u "":YOUR_PAT https://dev.azure.com/YOUR_ORG/_apis/projects
```

**Gitea:**
```bash
# Verify token
curl -H "Authorization: token YOUR_TOKEN" https://your-gitea-instance/api/v1/user
```

### Configuration Review
Check your relay configuration for correct base URLs and credentials:

```yaml
scm:
  providers:
    github:
      base_url: "https://api.github.com"
      token: "<SECRET>"
    gitlab:
      base_url: "https://gitlab.com/api/v4"
      token: "<SECRET>"
    # Other providers...
```

### Rate Limiting
Most SCM providers enforce rate limits. If hitting limits:
- GitHub: 60 requests/hour (unauthenticated), 5,000/hour (authenticated)
- GitLab: Varies by plan, typically 300-600 requests/minute
- Bitbucket: 1,000 requests/hour
- Azure DevOps: Account-level throttling based on usage

**Mitigation:**
```bash
# Check relay logs for rate limit headers
kubectl logs -n tekton-events-relay -l app=tekton-events-relay | grep -i "rate"

# Implement request queuing or retry logic in your pipeline
# Increase dedupe_size to reduce duplicate requests
```

---

## 3. Missing SCM Reference

**Symptoms:** Events fail with "missing repository reference" or "cannot determine target repository".

**Root Cause:** Tekton pipeline/task runs lack SCM annotations required to identify the repository.

### Required Annotations
Add these annotations to your Tekton TaskRun or PipelineRun:

```yaml
apiVersion: tekton.dev/v1beta1
kind: PipelineRun
metadata:
  name: my-pipeline-run
  annotations:
    scm.provider: "github"           # github, gitlab, bitbucket, azure-devops, gitea
    scm.repo-owner: "my-org"         # Organization or user
    scm.repo-name: "my-repository"   # Repository name (without .git)
    scm.commit-sha: "abc1234..."     # Full commit hash
    scm.repo-url: "https://github.com/my-org/my-repository"  # Optional
spec:
  # ... rest of PipelineRun spec
```

### Automated Annotation in CI/CD
Most CI/CD systems provide these values as environment variables:

**GitHub Actions:**
```yaml
annotations:
  scm.provider: "github"
  scm.repo-owner: "${{ github.repository_owner }}"
  scm.repo-name: "${{ github.event.repository.name }}"
  scm.commit-sha: "${{ github.sha }}"
```

**GitLab CI:**
```yaml
annotations:
  scm.provider: "gitlab"
  scm.repo-owner: "$CI_PROJECT_NAMESPACE"
  scm.repo-name: "$CI_PROJECT_NAME"
  scm.commit-sha: "$CI_COMMIT_SHA"
```

**Azure DevOps:**
```yaml
annotations:
  scm.provider: "azure-devops"
  scm.repo-owner: "$(System.TeamProject)"
  scm.repo-name: "$(Build.Repository.Name)"
  scm.commit-sha: "$(Build.SourceVersion)"
```

### Validation
```bash
# Check if annotations are present on a PipelineRun
kubectl get pipelinerun <name> -o yaml | grep "scm\."

# Use relay's validation command
relay validate --config config.yaml
```

---

## 4. Template Rendering Errors

**Symptoms:** Events fail with "template error" or "invalid template syntax" in relay logs.

**Common Issues:**
- Incorrect Go template syntax (mismatched braces)
- Referencing non-existent fields
- Missing context data

### Go Template Syntax
The relay uses Go's `text/template` package. Common syntax:

```go
// Field access
{{.buildActivation.PipelineRun.Metadata.Name}}

// Conditionals
{{if .buildActivation.Status.Conditions}}
  Pipeline succeeded
{{else}}
  Pipeline failed
{{end}}

// Loops
{{range .buildActivation.TaskRuns}}
  Task: {{.Metadata.Name}}
{{end}}

// Functions
{{printf "Task %s completed with status %s" .Name .Status}}
```

### Debug Template Issues
```bash
# Enable debug logging to see template rendering errors
kubectl set env deployment/tekton-events-relay -n tekton-events-relay \
  DEBUG=true LOG_LEVEL=debug

# Tail logs to see template errors
kubectl logs -n tekton-events-relay -l app=tekton-events-relay -f | grep -i template
```

### Available Fields in buildActivation
The template has access to the complete build activation data:

```go
{{.buildActivation.PipelineRun.Metadata.Name}}
{{.buildActivation.PipelineRun.Metadata.Namespace}}
{{.buildActivation.PipelineRun.Status.CompletionTime}}
{{.buildActivation.PipelineRun.Status.Conditions}}

{{range .buildActivation.TaskRuns}}
  {{.Metadata.Name}}
  {{.Status.CompletionTime}}
{{end}}

// SCM information (from annotations)
{{.repo.Owner}}
{{.repo.Name}}
{{.repo.URL}}
{{.commit.SHA}}
```

### Test Your Templates
Create a minimal template test:

```bash
cat > template_test.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: relay-template-test
data:
  test.tmpl: |
    PipelineRun: {{.buildActivation.PipelineRun.Metadata.Name}}
    Status: {{index .buildActivation.PipelineRun.Status.Conditions 0 "Type"}}
EOF

kubectl apply -f template_test.yaml
```

---

## 5. CEL Evaluation Failures

**Symptoms:** Event filtering fails with "CEL evaluation error" or "undefined field" messages.

**Root Cause:** CEL expressions reference fields that don't exist or have incorrect names.

### Available Fields in CEL Context
CEL expressions have access to:

```
// Build activation data
buildActivation.pipelineRun.metadata.name
buildActivation.pipelineRun.metadata.namespace
buildActivation.pipelineRun.status.conditions
buildActivation.taskRuns

// SCM information
repo.owner
repo.name
repo.url
commit.sha

// Event metadata
timestamp
eventID
```

### Common CEL Expressions

```celery
// Filter by namespace
buildActivation.pipelineRun.metadata.namespace == "production"

// Filter by pipeline name
startsWith(buildActivation.pipelineRun.metadata.name, "deploy-")

// Filter by status
buildActivation.pipelineRun.status.conditions[0].status == "True"

// Filter by repository
repo.name == "my-repository"

// Combine conditions
repo.owner == "my-org" && 
  startsWith(buildActivation.pipelineRun.metadata.name, "release-")
```

### Debug CEL Issues
```bash
# Check relay logs for CEL evaluation errors
kubectl logs -n tekton-events-relay -l app=tekton-events-relay | grep -i "cel"

# Enable verbose logging
kubectl set env deployment/tekton-events-relay -n tekton-events-relay \
  LOG_LEVEL=debug

# Validate CEL expressions in your config
relay validate --config config.yaml
```

### Validate Field Names
Use relay's CLI to check available fields:

```bash
relay describe-fields --config config.yaml
```

---

## 6. High Memory Usage

**Symptoms:** Relay pod consuming increasing memory, eventual OOMKilled events.

**Root Causes:**
- Large or frequent buildActivation objects not being cleaned up
- Inefficient deduplication settings
- Unbounded accumulator buffers

### Memory Optimization

**Adjust Deduplication Size:**
```yaml
# In relay configuration
relay:
  dedupe_size: 1000              # Default: 5000. Reduce to lower memory
  dedupe_ttl: "1h"               # Cache entries older than 1h
```

**Tune Accumulator Settings:**
```yaml
relay:
  accumulator:
    buffer_size: 100             # Max events before flush
    flush_interval: "30s"        # Flush period
    max_batch_size: 50           # Max events per batch
```

**Increase Pod Resources:**
```yaml
# In your Kubernetes deployment
resources:
  requests:
    memory: "512Mi"
    cpu: "250m"
  limits:
    memory: "1Gi"                # Increase if needed
    cpu: "500m"
```

### Monitor Memory Usage
```bash
# Check current memory usage
kubectl top pod -n tekton-events-relay -l app=tekton-events-relay

# Watch memory over time
kubectl top pod -n tekton-events-relay -l app=tekton-events-relay --containers

# Get memory metrics from Prometheus (if installed)
kubectl logs -n tekton-events-relay -l app=tekton-events-relay | grep -i "memory\|goroutine"
```

### Profile Memory Usage
```bash
# Enable profiling (if supported by relay)
kubectl set env deployment/tekton-events-relay -n tekton-events-relay \
  ENABLE_PPROF=true

# Access pprof endpoint
kubectl port-forward -n tekton-events-relay svc/tekton-events-relay 6060:6060
# Then visit http://localhost:6060/debug/pprof/heap
```

---

## General Debugging Commands

### Check Relay Pod Status
```bash
# Describe pod to see events and status
kubectl describe pod -n tekton-events-relay -l app=tekton-events-relay

# Check pod logs with more context
kubectl logs -n tekton-events-relay -l app=tekton-events-relay --previous
```

### Validate Configuration
```bash
# Validate relay configuration file
relay validate --config config.yaml

# Dry-run with sample event
relay validate --config config.yaml --dry-run
```

### Test Event Processing
```bash
# Send test event to relay
curl -X POST http://relay-service:8080 \
  -H "Content-Type: application/cloudevents+json" \
  -d '{
    "specversion": "1.0",
    "type": "dev.tekton.event.v1.pipelinerun",
    "source": "tekton",
    "id": "test-event",
    "data": {...}
  }'
```

### Check Network & Connectivity
```bash
# Verify relay is reachable
kubectl get endpoints -n tekton-events-relay
kubectl get service -n tekton-events-relay

# Test DNS resolution from Tekton pods
kubectl exec -n tekton-pipelines -it <tekton-pod> -- nslookup tekton-events-relay.tekton-events-relay
```

---

## Getting Help

If you've tried these troubleshooting steps without success:

1. **Check logs with full context:**
   ```bash
   kubectl logs -n tekton-events-relay -l app=tekton-events-relay --all-containers
   ```

2. **Collect diagnostic information:**
   ```bash
   kubectl get all -n tekton-events-relay
   kubectl describe nodes
   kubectl get events -n tekton-events-relay
   ```

3. **File an issue** on the [GitHub repository](https://github.com/your-org/tekton-events-relay/issues) with:
   - Relay version
   - Kubernetes version
   - Configuration (with sensitive data removed)
   - Relevant logs
   - Steps to reproduce
