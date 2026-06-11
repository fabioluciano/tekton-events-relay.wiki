# Actions

Actions are what an SCM instance *does* when an event matches. Each action is declared under its instance's `actions:` list, and every action is independently gated by its own [`when` CEL expression](CEL-Expressions) and optional name [filters](#name-filters).

```yaml
scm:
  github:
    - name: github          # ← matched by the scm.provider annotation
      enabled: true
      auth:
        secret_name: github-token
      actions:
        - name: ci-status
          type: commit_status
          enabled: true
          when: 'isPipelineRun()'
        - name: pr-summary
          type: pr_comment
          enabled: true
          mode: upsert
          when: 'isPipelineRun() && stateIn("success", "failure")'
          template: |
            ## Pipeline {{.State}}
            **Run:** {{.RunName}} · **Commit:** `{{.CommitSHA}}`
            {{if .TargetURL}}[Logs]({{.TargetURL}}){{end}}
```

Availability per provider: see the [capability matrix](Home#capability-matrix).

## `commit_status`

Sets the commit/PR status (the check that branch protection can require). Uses the [`scm.context` annotation](Annotations) as the check name. Tekton states map per provider (e.g. `running → pending` on GitHub/Gitea, `INPROGRESS` on Bitbucket).

### Granular per-task statuses (`context_per_task`)

```yaml
- name: ci-status
  type: commit_status
  enabled: true
  context_per_task: true
```

With `context_per_task: true`, **TaskRun** events report under `<context>/<task>` (e.g. `tekton/ci/build`, `tekton/ci/test`) instead of one shared context — so branch protection can require exactly the checks that matter. PipelineRun events keep the plain context.

## Comments: `pr_comment`, `issue_comment`, `discussion_comment`, `commit_comment`

All render a [Go template](Templates) and post it:

- `pr_comment` — needs the `scm.pr-number` annotation.
- `issue_comment` — needs `scm.issue-number` (GitHub, Gitea).
- `discussion_comment` — needs `scm.discussion-number` (GitHub, via GraphQL).
- `commit_comment` — comments **on the commit itself**; covers direct pushes where no PR exists (GitHub, GitLab). Needs only `scm.commit-sha`.

### Idempotent comments (`mode: upsert`)

```yaml
- name: pr-summary
  type: pr_comment
  mode: upsert        # default: create
```

In `upsert` mode the relay embeds an invisible HTML marker (`<!-- tekton-events-relay:<run-uid>:<action> -->`) in the comment and, on later events for the **same run**, edits that comment instead of posting a new one. This makes comments idempotent across Tekton retransmissions, pod restarts and multiple replicas — the dedup state lives in the PR itself. A running→success transition produces *one* comment that updates in place.

Supported: GitHub, GitLab, Gitea, Bitbucket Cloud, and `issue_comment` where available. Bitbucket Server and Azure DevOps fall back to `create` (a startup warning is logged). If listing existing comments fails, the relay falls back to creating one — an API hiccup never blocks the notification.

## `label`

Declarative label management on the PR/issue. The action's `when` is the **only** trigger; the action itself just declares the effect:

```yaml
- name: ci-labels
  type: label
  enabled: true
  when: 'stateIn("running", "success", "failure", "error")'
  labels:
    add: ["ci::{{.State}}"]                       # Go-templated
    remove: ["ci::running", "ci::success", "ci::failure", "ci::error"]
```

Semantics:

- **Remove runs before add**, so a name in both lists converges to "present".
- Removing an absent label is success, not an error — the whole action is idempotent.
- Entries are Go templates over the [event](Templates#available-fields) (`ci::{{.State}}` covers all states with one action).
- Missing repo labels are auto-created: GitHub creates them natively; on Gitea the relay creates them with a default color; GitLab creates them implicitly.
- Targets the PR if `scm.pr-number` is set, else the issue if `scm.issue-number` is set; otherwise the event is skipped.

Legacy form (still works, logged as deprecated): `success_label:` / `failure_label:` with the state switch built in.

## `check_run` (GitHub)

Rich check UI with title/summary from the template. Use instead of `commit_status` when you want markdown output attached to the check.

## `deployment_status`

Records the run as a **deployment to an environment** — it shows up in GitHub's *Environments* tab / GitLab's *Environments* page. The environment name comes from the `scm.context` annotation (default `production`).

- **GitHub** — creates the deployment and its status transitions.
- **GitLab** — creates a deployment via the Deployments API (`running`/`success`/`failed`/`canceled`; `pending` events are skipped).

Gate it with `when` so only your deploy pipelines trigger it:

```yaml
- name: track-prod-deploys
  type: deployment_status
  enabled: true
  when: 'isPipelineRun() && event.PipelineName.startsWith("deploy-")'
```

## Name filters

Independent of `when`, every action accepts allow/deny lists matched against the Tekton resource names:

```yaml
filter:
  pipelines:
    allow: ["ci-pipeline", "release-pipeline"]
  tasks:
    deny: ["noisy-lint-task"]
```

Available lists: `tasks`, `pipelines`, `custom_runs`, `event_listeners`.
