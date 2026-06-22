# Tekton Events Relay

**Tekton emits CloudEvents. Your platforms get updated. Automatically.**

Tekton Events Relay is a production-ready CloudEvents bridge that turns Tekton `PipelineRun`/`TaskRun` events into commit statuses, PR comments, labels, deployments and chat notifications — across **6 SCM platforms** and **8 notification channels**, with CEL-based routing and Go-template customization.

```mermaid
flowchart LR
    TK[Tekton Pipelines] -- CloudEvents --> R{{Tekton Events Relay}}
    R -- statuses · comments · labels · deployments --> SCM[GitHub · GitLab · Gitea<br/>Bitbucket · Azure DevOps · SourceHut]
    R -- notifications --> CHAT[Slack · Teams · Discord]
    R -- alerts & markers --> OPS[PagerDuty · Datadog<br/>Grafana · Sentry]
    R -- JSON payloads --> HOOK[Generic Webhooks]
```

## Why use it?

Without the relay, reporting CI status means adding notification `Task`s and `finally` blocks to **every pipeline**, duplicating credentials and API logic everywhere. With the relay, pipelines stay clean: one deployment, one config, and routing decisions live in [CEL expressions](CEL-Expressions) — not in pipeline YAML.

The only integration contract is a set of [annotations](Annotations) on your `PipelineRun`s (set once in your `TriggerTemplate`). **No extra Tasks, steps, sidecars or results required.**

## Start here

| I want to… | Go to |
|---|---|
| Get it running in 10 minutes | [Quickstart](Quickstart) |
| Install and tune the Helm chart | [Installation](Installation) |
| Understand the annotation contract | [Annotations](Annotations) |
| See every config option | [Configuration Reference](Configuration-Reference) |
| Pick actions per provider | [Actions](Actions) |
| Filter and route events | [CEL Expressions](CEL-Expressions) |
| Customize messages | [Templates](Templates) |
| Run it in production | [Operations](Operations) · [Observability](Observability) |
| Understand the internals | [Architecture](Architecture) |
| Fix something | [Troubleshooting](Troubleshooting) |

## Capability matrix

| Action | GitHub | GitLab | Gitea | Bitbucket | Azure DevOps | SourceHut |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| `commit_status` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `commit_comment` | ✅ | ✅ | — | — | — | — |
| `pr_comment` (+ upsert) | ✅ | ✅ | ✅ | ✅* | ✅ | — |
| `issue_comment` | ✅ | ✅ | ✅ | — | — | — |
| `discussion_comment` | ✅ | ✅† | — | — | — | — |
| `check_run` | ✅ | — | — | — | — | — |
| `deployment_status` | ✅ | ✅ | — | — | — | — |
| `label` (add/remove) | ✅ | ✅ | ✅ | — | ✅ | — |

\* Bitbucket Cloud supports `mode: upsert`; Bitbucket Server falls back to `create`. † GitLab `discussion_comment` posts a resolvable MR discussion thread (MR-only).

**Notifiers:** [Slack, Microsoft Teams, Discord, PagerDuty, Datadog, Grafana annotations, Sentry releases and generic Webhooks](Notifiers).

## Production-ready by default

- **Reliability** — exponential-backoff retries with jitter and `Retry-After` awareness, per-handler timeouts, HTTP 503 back-pressure, [dead letter queue with replay](Operations#dead-letter-queue).
- **Correctness** — event deduplication, [idempotent comments (`mode: upsert`)](Actions#idempotent-comments-mode-upsert), pluggable [state backends](Operations#state-backends) (memory / Valkey / Olric) for multi-replica deployments.
- **Operations** — [hot configuration reload](Operations#configuration-hot-reload), rich `/readyz`, Prometheus metrics, OpenTelemetry tracing.
- **Security** — HMAC webhook validation with replay protection, native TLS, custom CA support, Cosign-signed releases.
