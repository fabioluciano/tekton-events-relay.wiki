# Configuration Reference

This document provides a complete reference for all configuration options in tekton-events-relay.

## Validation

You can validate your configuration file before deploying:

```bash
relay validate --config config.yaml
```

---

## Top-Level Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `server` | Server | Yes | - | HTTP server configuration |
| `logging` | LoggingConfig | No | `level: info` | Logging configuration |
| `tracing` | TracingConfig | No | - | OpenTelemetry tracing configuration |
| `dashboard_url` | string | No | - | Base URL for Tekton Dashboard links |
| `dedupe_size` | int | No | `10000` | Size of deduplication cache |
| `filter` | FilterConfig | No | See Filter section | Event type filtering |
| `accumulator` | AccumulatorConfig | No | - | F3 accumulator for aggregating TaskRun events |
| `scm` | SCMConfig | Yes | - | SCM provider configurations |
| `notifiers` | NotifiersConfig | No | - | Generic notifier configurations |

---

## Server Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `addr` | string | No | `:8080` | Server listen address |
| `metrics_addr` | string | No | - | Prometheus metrics endpoint address |
| `read_timeout_sec` | int | No | `10` | HTTP read timeout in seconds |
| `write_timeout_sec` | int | No | `10` | HTTP write timeout in seconds |
| `shutdown_timeout_sec` | int | No | `30` | Graceful shutdown timeout in seconds |
| `max_body_size` | int64 | No | `1048576` (1MB) | Maximum request body size in bytes |
| `rate_limit` | RateLimitConfig | No | See RateLimit section | Rate limiting configuration |
| `auth` | AuthConfig | No | - | Authentication configuration |

### Rate Limit Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | bool | No | `false` | Enable rate limiting |
| `requests_per_second` | float64 | No | `100.0` | Maximum requests per second |
| `burst` | int | No | `200` | Burst size for rate limiter |

### Auth Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | bool | No | `false` | Enable authentication |
| `type` | string | Required when enabled | - | Auth type: `hmac-sha256`, `bearer` |
| `secret_ref` | string | Required when enabled | - | Secret reference for auth credentials |

---

## Logging Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `level` | string | No | `info` | Log level: `debug`, `info`, `warn`, `error` |
| `verbose` | VerboseConfig | No | - | Verbose logging options (only apply when level=debug) |

### Verbose Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `caller` | bool | No | `false` | Show file:line in logs |
| `http_calls` | bool | No | `false` | Log HTTP request/response details |
| `payloads` | bool | No | `false` | Log request/response payloads |

---

## Tracing Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `endpoint` | string | No | - | OpenTelemetry collector endpoint |
| `service_name` | string | No | `tekton-events-relay` | Service name for traces |

---

## Filter Configuration

Controls which event types are processed by the relay.

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `allow_taskrun` | bool | No | `false` | Process TaskRun events |
| `allow_pipelinerun` | bool | No | `true` (if no filters set) | Process PipelineRun events |
| `allow_customrun` | bool | No | `false` | Process CustomRun events |
| `allow_eventlistener` | bool | No | `false` | Process EventListener events |
| `ignore_unknown` | bool | No | `true` (if no filters set) | Ignore unknown event types |

---

## Accumulator Configuration

The F3 accumulator aggregates TaskRun events into pipeline summaries.

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | bool | No | `false` | Enable F3 accumulator |
| `ttl` | duration | No | - | Time-to-live for accumulated events |
| `max_size` | int | No | - | Maximum size of accumulator cache |

---

## SCM Configuration

The `scm` section contains configurations for source code management providers.

### GitHub

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Instance name |
| `enabled` | bool | No | `false` | Enable this instance |
| `base_url` | string | Required for enabled | - | GitHub API base URL |
| `insecure_skip_verify` | bool | No | `false` | Skip TLS verification |
| `auth` | GitHubAuth | No | - | Authentication configuration |
| `actions` | []Action | No | - | List of actions to perform |

#### GitHub Auth

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `secret_file` | string | Yes (or app_id) | - | Path to file containing token |
| `secret_key` | string | No | `token` | Key to read from secret file |
| `app_id` | int64 | Yes (or secret_file) | - | GitHub App ID |
| `installation_id` | int64 | Required with app_id | - | GitHub App installation ID |

### GitLab

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Instance name |
| `enabled` | bool | No | `false` | Enable this instance |
| `auth` | GitLabAuth | No | - | Authentication configuration |
| `auth.secret_file` | string | Required for enabled (or oauth2) | - | Path to file containing token |
| `auth.secret_key` | string | No | `token` | Key to read from secret file |
| `auth.oauth2.client_id_file` | string | Required when using oauth2 | - | Path to file containing OAuth2 client ID |
| `auth.oauth2.client_id_key` | string | No | - | Key within client ID file |
| `auth.oauth2.client_secret_file` | string | Required when using oauth2 | - | Path to file containing OAuth2 client secret |
| `auth.oauth2.client_secret_key` | string | No | - | Key within client secret file |
| `auth.oauth2.token_url` | string | Required when using oauth2 | - | OAuth2 token endpoint URL |
| `base_url` | string | Required for enabled | - | GitLab API base URL |
| `insecure_skip_verify` | bool | No | `false` | Skip TLS verification |
| `actions` | []Action | No | - | List of actions to perform |

### Gitea

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Instance name |
| `enabled` | bool | No | `false` | Enable this instance |
| `auth` | GiteaAuth | No | - | Authentication configuration |
| `auth.secret_file` | string | Required for enabled (or oauth2) | - | Path to file containing token |
| `auth.secret_key` | string | No | `token` | Key to read from secret file |
| `auth.oauth2.client_id_file` | string | Required when using oauth2 | - | Path to file containing OAuth2 client ID |
| `auth.oauth2.client_id_key` | string | No | - | Key within client ID file |
| `auth.oauth2.client_secret_file` | string | Required when using oauth2 | - | Path to file containing OAuth2 client secret |
| `auth.oauth2.client_secret_key` | string | No | - | Key within client secret file |
| `auth.oauth2.token_url` | string | Required when using oauth2 | - | OAuth2 token endpoint URL |
| `base_url` | string | Required for enabled | - | Gitea API base URL |
| `insecure_skip_verify` | bool | No | `false` | Skip TLS verification |
| `actions` | []Action | No | - | List of actions to perform |

### Azure DevOps

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Instance name |
| `enabled` | bool | No | `false` | Enable this instance |
| `secret_file` | string | Required for enabled | - | Path to file containing token |
| `secret_key` | string | No | `token` | Key to read from secret file |
| `base_url` | string | Required for enabled | - | Azure DevOps base URL |
| `genre` | string | Yes | - | Azure DevOps organization genre |
| `insecure_skip_verify` | bool | No | `false` | Skip TLS verification |
| `actions` | []Action | No | - | List of actions to perform |

### Bitbucket

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Instance name |
| `variant` | string | Yes | - | Variant: `cloud` or `server` |
| `enabled` | bool | No | `false` | Enable this instance |
| `auth` | object | Required for enabled | - | Authentication config (variant-dependent) |
| `auth.username_file` | string | Required for cloud basic auth | - | Path to file containing username |
| `auth.username_key` | string | No | `username` | Key to read from username file |
| `auth.app_password_file` | string | Required for cloud basic auth | - | Path to file containing app password |
| `auth.app_password_key` | string | No | `app_password` | Key to read from app password file |
| `auth.oauth2` | object | Optional for cloud | - | OAuth2 client credentials config |
| `auth.oauth2.client_id_file` | string | Required when using OAuth2 | - | Path to file containing OAuth2 client ID |
| `auth.oauth2.client_secret_file` | string | Required when using OAuth2 | - | Path to file containing OAuth2 client secret |
| `auth.oauth2.token_url` | string | Required when using OAuth2 | - | OAuth2 token endpoint URL |
| `auth.token_file` | string | Required for server | - | Path to file containing token |
| `auth.token_key` | string | No | `token` | Key to read from token file |
| `base_url` | string | Required for enabled | - | Bitbucket API base URL |
| `insecure_skip_verify` | bool | No | `false` | Skip TLS verification |
| `actions` | []Action | No | - | List of actions to perform |

### SourceHut

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Instance name |
| `enabled` | bool | No | `false` | Enable this instance |
| `auth` | SourceHutAuth | No | - | Authentication configuration |
| `auth.secret_file` | string | Required for enabled | - | Path to file containing token |
| `auth.secret_key` | string | No | `token` | Key to read from secret file |
| `base_url` | string | Required for enabled | - | SourceHut API base URL |
| `insecure_skip_verify` | bool | No | `false` | Skip TLS verification |
| `actions` | []Action | No | - | List of actions to perform |

---

## Actions Configuration

Actions are configured within SCM instances to define what operations to perform.

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Action name |
| `type` | string | Yes | - | Action type (see below) |
| `enabled` | bool | No | `false` | Enable this action |
| `when` | string | No | - | CEL expression for conditional execution |
| `template` | string | No | - | Go template for comment/webhook body |
| `success_label` | string | No | - | Label to add on success (label action) |
| `failure_label` | string | No | - | Label to add on failure (label action) |
| `filter` | ActionFilterConfig | No | - | Action-level filtering |

### Action Types

- `commit_status` - Update commit status
- `pr_comment` - Post PR comment
- `issue_comment` - Post issue comment
- `label` - Add labels
- `discussion_comment` - Post discussion comment
- `check_run` - Create check run
- `deployment_status` - Update deployment status

### Action Filter Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `tasks` | FilterList | No | - | Filter TaskRuns |
| `pipelines` | FilterList | No | - | Filter PipelineRuns |
| `custom_runs` | FilterList | No | - | Filter CustomRuns |
| `event_listeners` | FilterList | No | - | Filter EventListeners |

#### Filter List

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `allow` | []string | No | - | Allow list of names (regex patterns) |
| `deny` | []string | No | - | Deny list of names (regex patterns) |

---

## Notifiers Configuration

The `notifiers` section contains configurations for generic notification providers.

### Slack

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Notifier name |
| `enabled` | bool | No | `false` | Enable this notifier |
| `auth` | SlackAuth | Required for enabled | - | Authentication block (webhook URL or bot token) |
| `channel` | string | No | - | Override channel |
| `username` | string | No | - | Override username |
| `icon_emoji` | string | No | - | Bot icon emoji |
| `when` | string | Required for enabled | - | CEL expression for conditional execution |
| `template` | string | No | - | Go template for message body |

#### Slack Auth — Webhook URL Mode

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `auth.webhook_url_file` | string | Yes (this mode) | - | Path to file containing the Slack webhook URL |

#### Slack Auth — Bot Token Mode

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `auth.bot_token.token_file` | string | Yes (this mode) | - | Path to file containing the `xoxb-` Bot Token |
| `auth.bot_token.channel_id` | string | Yes (this mode) | - | Slack channel ID to post to (e.g., `C0123456789`) |

### Microsoft Teams

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Notifier name |
| `enabled` | bool | No | `false` | Enable this notifier |
| `auth.webhook_url_file` | string | Required for enabled | - | Path to file containing webhook URL |
| `auth.webhook_url_key` | string | No | `webhook_url` | Key to read from webhook URL file |
| `when` | string | Required for enabled | - | CEL expression for conditional execution |
| `template` | string | No | - | Go template for message body |

### Discord

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Notifier name |
| `enabled` | bool | No | `false` | Enable this notifier |
| `auth` | DiscordAuth | Required for enabled | - | Authentication block (webhook URL or bot token) |
| `username` | string | No | - | Override username |
| `when` | string | Required for enabled | - | CEL expression for conditional execution |
| `template` | string | No | - | Go template for message body |

#### Discord Auth — Webhook URL Mode

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `auth.webhook_url_file` | string | Yes (this mode) | - | Path to file containing the Discord webhook URL |

#### Discord Auth — Bot Token Mode

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `auth.bot_token.token_file` | string | Yes (this mode) | - | Path to file containing the Discord Bot Token |
| `auth.bot_token.channel_id` | string | Yes (this mode) | - | Discord channel snowflake ID (quoted string) |

### PagerDuty

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Notifier name |
| `enabled` | bool | No | `false` | Enable this notifier |
| `auth.integration_key_file` | string | Required for enabled | - | Path to file containing integration key |
| `auth.integration_key_key` | string | No | `integration_key` | Key to read from integration key file |
| `severity` | string | No | `error` | Event severity: `critical`, `error`, `warning`, `info` |
| `when` | string | Required for enabled | - | CEL expression for conditional execution |

### Datadog

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Notifier name |
| `enabled` | bool | No | `false` | Enable this notifier |
| `auth.api_key_file` | string | Required for enabled | - | Path to file containing API key |
| `auth.api_key_key` | string | No | `api_key` | Key to read from API key file |
| `site` | string | No | `datadoghq.com` | Datadog site (e.g., `datadoghq.eu`, `us3.datadoghq.com`) |
| `tags` | []string | No | - | Event tags in `key:value` format |
| `when` | string | Required for enabled | - | CEL expression for conditional execution |

### Webhook

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | - | Notifier name |
| `enabled` | bool | No | `false` | Enable this notifier |
| `url_file` | string | Required for enabled | - | Path to file containing webhook URL |
| `url_key` | string | No | `url` | Key to read from URL file |
| `auth` | WebhookAuthConfig | No | - | Authentication configuration |
| `transform` | string | No | - | gojq expression to transform payload |
| `headers` | map[string]string | No | - | Additional HTTP headers |
| `when` | string | Required for enabled | - | CEL expression for conditional execution |

#### Webhook Auth Configuration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Auth type: `bearer`, `basic`, `apikey`, `hmac` |
| `token_file` | string | Required for bearer/apikey | - | Path to file containing token |
| `username_file` | string | Required for basic | - | Path to file containing username |
| `password_file` | string | Required for basic | - | Path to file containing password |
| `header` | string | Required for apikey | - | Header name (e.g., X-API-Key) |
| `secret_file` | string | Required for hmac | - | Path to file containing HMAC secret |

---

## Environment Variable Expansion

Configuration values support environment variable expansion using the syntax `${VAR_NAME}`:

```yaml
server:
  addr: ${SERVER_ADDR}
scm:
  github:
    - name: main
      secret_file: ${GITHUB_TOKEN_FILE}
```
