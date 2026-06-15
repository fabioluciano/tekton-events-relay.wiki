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

## Large templates

For long templates, keep them in the chart's `<fullname>-templates` ConfigMap (`configmap-templates.yaml`) instead of inlining YAML strings, and reference them with:

```yaml
template:
  configmapRef:
    key: slack.tpl
```

The `name` field is optional. When omitted, the default ConfigMap (`tekton-events-relay-templates`) is used. To reference a custom ConfigMap:

```yaml
template:
  configmapRef:
    name: my-custom-templates
    key: slack.tpl
```

For short templates, use an inline string directly:

```yaml
template: |
  Pipeline {{.State}}: {{.RunName}}
  Commit: {{.CommitSHA}}
```
