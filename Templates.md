# Templates

Comment bodies, chat messages and check-run output are rendered with Go [`text/template`](https://pkg.go.dev/text/template), executed against the event. Label entries (`labels.add`/`remove`) use the same engine.

```yaml
template: |
  ## Pipeline {{.State}}{{if eq .State "success"}} ✅{{else}} ❌{{end}}
  **Pipeline:** {{.PipelineName}} · **Run:** {{.RunName}}
  **Commit:** `{{ .CommitSHA | trunc 8 }}`
  {{- if .TargetURL }}
  [View logs]({{.TargetURL}})
  {{- end }}
```

## Available fields

The template context is the same event the [CEL layer](CEL-Expressions#the-event-object) sees — identical names, accessed with a leading dot:

`{{.State}}`, `{{.Resource}}`, `{{.Provider}}`, `{{.RunName}}`, `{{.RunID}}`, `{{.Namespace}}`, `{{.PipelineName}}`, `{{.TaskName}}`, `{{.PipelineTaskName}}`, `{{.PipelineDisplayName}}`, `{{.TaskDisplayName}}`, `{{.TriggerName}}`, `{{.EventListenerName}}`, `{{.TaskCount}}`, `{{.CommitSHA}}`, `{{.Context}}`, `{{.Description}}`, `{{.TargetURL}}`, `{{.APIBaseURL}}`, `{{.Repo.Owner}}`, `{{.Repo.Name}}`, `{{.Repo.ID}}`, `{{.Repo.Workspace}}`, `{{.Repo.Project}}`, `{{.Repo.Org}}`, `{{.IsFinallyTask}}`, `{{.SCMEventType}}`, `{{.StartedAt}}`, `{{.FinishedAt}}`.

Pointer fields — guard before dereferencing:

```
{{ if .PRNumber }}PR #{{ .PRNumber }}{{ end }}
```

Tekton results (slice of `{Name, Value}`):

```
{{ range .Results }}{{ if eq .Name "IMAGE_DIGEST" }}Image: `{{ .Value }}`{{ end }}{{ end }}
```

## Functions

### Sprig

The full [Sprig](https://masterminds.github.io/sprig/) function library is available: `upper`, `lower`, `title`, `trim`, `trunc`, `replace`, `default`, `now`, `date`, `add`, `printf`, `join`, `ternary`, …

```
{{ .CommitSHA | trunc 8 }}
{{ .Description | default "no description" }}
{{ ternary "✅" "❌" (eq .State "success") }}
```

### Domain helpers

Provider-aware helpers that override any Sprig equivalent:

| Function | Example | Renders |
|---|---|---|
| `IssueRef provider n` | `{{ IssueRef .Provider .IssueNumber }}` | `#42` in the provider's linking syntax |
| `PRRef provider n` | `{{ PRRef .Provider .PRNumber }}` | PR/MR reference (`#42`, `!42` on GitLab) |
| `UserMention provider user` | `{{ UserMention .Provider "alice" }}` | `@alice` in the provider's syntax |
| `Truncate s n` | `{{ Truncate .Description 200 }}` | Rune-aware truncation with ellipsis |

## Per-surface notes

- **GitHub / Gitea / GitLab comments** — full Markdown (tables, details/summary, emoji).
- **Slack** — Slack *mrkdwn*: `*bold*`, `<url|text>` links, `:emoji:`.
- **Teams** — rendered into an Adaptive Card; keep it short.
- **Discord** — Discord Markdown.
- **Webhook** — no template; shape the JSON with the `transform` (gojq) expression instead, see [Notifiers](Notifiers#generic-webhook).

## Accumulator summary template

The [accumulator](Configuration-Reference#accumulator) renders a different context, `SummaryData`:

```
{{.PipelineName}} {{.RunName}} {{.State}}
{{ range .Tasks }}{{ .Emoji }} {{ .Name }} — {{ .State }} ({{ .Duration }})
{{ end }}
```

Fields: `.PipelineName`, `.RunName`, `.State`, and `.Tasks[]` with `.Name`, `.State`, `.Emoji`, `.Duration`. Without a custom template you get a Markdown table.

## Supplying a template

Every templatable field (`template`, and email's `subject`) accepts up to **three** forms in the Helm chart. There are **no hardcoded template defaults in the application code**. For the **required-template** notifiers (`email`, `grafana`, and the jira comment action), omitting the field makes the chart wire in a shipped default from its `tekton-events-relay-templates` ConfigMap (`configmap-templates.yaml`). For **optional-template** handlers (slack, teams, discord, webhook, and all SCM comment actions), omitting the field is valid and uses the handler's built-in fallback — no shipped default is wired. See the category breakdown below.

**1. Inline** — short templates, written directly in `values.yaml`:

```yaml
template: |
  Pipeline {{.State}}: {{.RunName}}
  Commit: {{.CommitSHA}}
```

**2. ConfigMap reference** — long templates, kept in a ConfigMap and mounted at `/etc/templates`:

```yaml
template:
  configmapRef:
    name: my-custom-templates   # optional; defaults to tekton-events-relay-templates
    key: slack.tpl
```

**3. Omitted** — leave the field out and the chart points at the shipped default:

| Notifier | Field | Default key |
|---|---|---|
| email | `subject` | `email-subject.tmpl` |
| email | `template` | `email-default.tmpl` |
| grafana | `template` | `deploy-marker.tmpl` |
| jira (comment) | `template` | `jira-comment.tmpl` |
| slack / teams / discord | `template` | `slack-default.tmpl` / `teams-default.tmpl` / `discord-default.tmpl` |
| SCM comments / check-run | `template` | per-provider (e.g. `github-pr-comment.tmpl`) |

> **Raw app config (non-Helm):** if you run the binary with a hand-written config (see [examples/config.yaml](https://github.com/fabioluciano/tekton-events-relay/blob/main/wiki/examples/config.yaml)), a template field is **either** an inline string **or** an absolute file path beginning with `/` (e.g. `/etc/templates/slack.tmpl`). The chart's `configmapRef` form is sugar that resolves to such a path. There are no in-code defaults, so the field is required — mount the templates ConfigMap and point at it.
