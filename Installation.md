# Installation Guide

This guide covers installing tekton-events-relay in your Kubernetes cluster using Helm, configuring Tekton to send events, and setting up local development.

## Prerequisites

Before installing tekton-events-relay, ensure you have:

- **Kubernetes 1.24+** - Check with `kubectl version --short`
- **Tekton Pipelines 0.50+** - Verify with `kubectl get ns tekton-pipelines`
- **Helm 3.x** - Install from [helm.sh](https://helm.sh/docs/intro/install/)
- **kubectl** configured to access your cluster

## Helm Installation

### 1. Add the Helm Repository

The chart is hosted on GitHub Container Registry (GHCR):

```bash
helm repo add tekton-events-relay oci://ghcr.io/fabioluciano/charts
helm repo update
```

### 2. Create Values File

Create a `values.yaml` file with your configuration. Here's a full example with GitHub and Slack integrations:

```yaml
replicaCount: 2

image:
  repository: ghcr.io/fabioluciano/tekton-events-relay
  pullPolicy: IfNotPresent
  tag: ""  # defaults to chart appVersion

# Server configuration
config:
  server:
    addr: ":8080"
    read_timeout_sec: 10
    write_timeout_sec: 10
    shutdown_timeout_sec: 30
    max_body_size: 1048576  # 1MB

  dashboard_url: "https://tekton.company.example.com"
  dedupe_size: 10000

  logging:
    level: "info"
    verbose:
      caller: false
      http_calls: false
      payloads: false

  # Event filtering
  filter:
    allow_taskrun: true
    allow_pipelinerun: true
    allow_customrun: false
    allow_eventlistener: false
    ignore_unknown: true

  # GitHub SCM provider
  scm:
    github:
      - name: default
        enabled: true
        base_url: "https://api.github.com"
        auth:
          secret_file: /etc/secrets/github-token
        actions:
          - name: commit-status
            type: commit_status
            enabled: true
            when: 'event.Resource == "pipelinerun"'
          - name: pr-comment
            type: pr_comment
            enabled: true
            when: 'stateIn("success", "failure")'
            template: |
              ## Pipeline {{.State}}
              **Run:** {{.RunName}}
              **Commit:** {{.CommitSHA}}
              {{if .TargetURL}}[View Results]({{.TargetURL}}){{end}}

  # Slack notifier
  notifiers:
    slack:
      - name: main-channel
        enabled: true
        webhook_url_file: /etc/secrets/slack-webhook
        channel: "#ci-notifications"
        username: "Tekton CI"
        icon_emoji: ":robot_face:"
        when: 'event.State == "failure" || event.State == "error"'
        template: |
          :warning: *Pipeline {{.State}}*
          *Run:* `{{.RunName}}`
          *Commit:* `{{.CommitSHA}}`
          {{if .TargetURL}}<{{.TargetURL}}|View in Dashboard>{{end}}

# Resource limits
resources:
  limits:
    cpu: 500m
    memory: 256Mi
    ephemeral-storage: 256Mi
  requests:
    cpu: 100m
    memory: 64Mi
    ephemeral-storage: 100Mi

# Pod disruption budget for high availability
podDisruptionBudget:
  minAvailable: 1

# Service configuration
service:
  type: ClusterIP
  port: 80
  targetPort: 8080

# Pod anti-affinity for spreading across nodes
affinity:
  mode: soft
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
              - key: app.kubernetes.io/name
                operator: In
                values:
                  - tekton-events-relay
          topologyKey: kubernetes.io/hostname

# Network policy to restrict traffic
networkPolicy:
  enabled: true

# Prometheus monitoring (optional)
monitoring:
  serviceMonitor:
    enabled: false
```

### 3. Create Secrets

Create the necessary secrets for authentication:

**GitHub Token:**
```bash
kubectl create secret generic github-default-token \
  --from-literal=token="ghp_your_github_token_here" \
  -n tekton-events-relay
```

**Slack Webhook:**
```bash
kubectl create secret generic slack-webhook \
  --from-literal=webhook_url="https://hooks.slack.com/services/YOUR/WEBHOOK/URL" \
  -n tekton-events-relay
```

### 4. Install the Chart

```bash
helm upgrade --install tekton-events-relay \
  oci://ghcr.io/fabioluciano/charts/tekton-events-relay \
  --namespace tekton-events-relay \
  --create-namespace \
  --values values.yaml \
  --wait
```

### 5. Verify the Installation

Check that all pods are running:

```bash
kubectl get pods -n tekton-events-relay

# Expected output:
# NAME                                    READY   STATUS    RESTARTS   AGE
# tekton-events-relay-xxxxx-yyyyy        1/1     Running   0          2m
# tekton-events-relay-xxxxx-zzzzz        1/1     Running   0          2m
```

Check the logs:

```bash
kubectl logs -f deployment/tekton-events-relay -n tekton-events-relay
```

## Configure Tekton Sink

After installation, configure Tekton Pipelines to send CloudEvents to the relay:

```bash
kubectl patch configmap config-defaults \
  -n tekton-pipelines \
  --type merge \
  -p '{"data":{"default-cloud-events-sink":"http://tekton-events-relay.tekton-events-relay.svc.cluster.local:8080"}}'
```

Verify the configuration:

```bash
kubectl get configmap config-defaults -n tekton-pipelines -o jsonpath='{.data.default-cloud-events-sink}'
```

## kubectl (Advanced - GitOps)

For GitOps workflows, use `helm template` to generate manifests:

```bash
# Generate manifests without installing
helm template tekton-events-relay \
  oci://ghcr.io/fabioluciano/charts/tekton-events-relay \
  --namespace tekton-events-relay \
  --values values.yaml > manifests.yaml

# Apply using kubectl
kubectl apply -f manifests.yaml
```

This approach:
- Allows version-controlled manifests
- Enables review before applying
- Integrates with GitOps tools (ArgoCD, Flux)
- Supports CI/CD pipelines

## Local Development

For local testing and development, use Docker Compose:

### Prerequisites

- Docker and Docker Compose
- ngrok (for receiving webhooks from GitHub/Slack)

### Setup

1. Create a `.env` file:

```bash
# GitHub token for API access
GITHUB_TOKEN=ghp_your_token

# Slack webhook URL
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/YOUR/WEBHOOK/URL

# ngrok public URL (obtained after ngrok starts)
NGROK_URL=https://xxxx-xx-xxx-xxx-xx.ngrok.io
```

2. Start Docker Compose with hot-reload:

```bash
docker-compose up -d
```

This starts:
- tekton-events-relay on `localhost:8080`
- ngrok tunnel to forward external webhooks
- Volume mount for config changes (hot-reload)

3. Update webhook configuration in `config.yaml`:

```yaml
config:
  server:
    addr: ":8080"
  # Enable GitHub with your token
  scm:
    github:
      - name: default
        enabled: true
        auth:
          secret_file: /etc/secrets/github-token
```

4. Test the relay:

```bash
# Health check
curl http://localhost:8080/healthz

# Ready check
curl http://localhost:8080/readyz

# Send a test event
curl -X POST http://localhost:8080 \
  -H "Content-Type: application/cloudevents+json" \
  -d '{"specversion":"1.0","type":"dev.tekton.event.pipelinerun.started.v1","id":"test-1"}'
```

5. View logs:

```bash
docker-compose logs -f tekton-events-relay
```

### Configuration Changes (Hot Reload)

Edit `config.yaml` in the volume mount. The container watches for changes and reloads automatically without restart.

6. Stop the environment:

```bash
docker-compose down
```

## Troubleshooting

### Pods not starting

Check pod events:
```bash
kubectl describe pod -n tekton-events-relay deployment/tekton-events-relay
```

### No events being received

Verify the Tekton sink configuration:
```bash
kubectl get configmap config-defaults -n tekton-pipelines -o yaml | grep cloud-events
```

### Authentication failures

Check secret was created correctly:
```bash
kubectl get secret github-default-token -n tekton-events-relay -o jsonpath='{.data.token}' | base64 -d
```

### Network policies blocking traffic

If using network policies, ensure tekton-events-relay can reach GitHub/Slack APIs:
```bash
kubectl exec -it pod/tekton-events-relay-xxxxx -n tekton-events-relay -- curl https://api.github.com
```

## Next Steps

- Review [Configuration Guide](./Configuration.md) for advanced settings
- Check [SCM Providers](./docs/scm-providers/) for provider-specific configuration
- See [Notifiers](./docs/notifiers/) for chat/alerting setup
