# Release Flow

This project uses [semantic-release](https://semantic-release.gitbook.io/) with [Conventional Commits](https://www.conventionalcommits.org/) to automate versioning, changelogs, and publishing.

## Branch Model

| Branch pattern | Channel | Version format | Purpose |
|----------------|---------|----------------|---------|
| `main` | stable | `X.Y.Z` | Production releases |
| `preview/**`, `preview-*` | preview | `X.Y.Z-preview.N` | Next release candidates |
| `beta/**`, `beta-*` | beta | `X.Y.Z-beta.N` | Unstable features |
| `alpha/**`, `alpha-*` | alpha | `X.Y.Z-alpha.N` | Experimental work |
| `N.x`, `N.N.x` | — | backport patch | LTS / maintenance |

### Promotion flow

```
alpha/* → beta/* → preview/* → main
```

Each merge upward triggers a new pre-release. Merging into `main` publishes the final stable release.

## Creating branches

```bash
# preview release for an upcoming feature
git checkout main && git pull
git checkout -b preview/my-feature
git push origin preview/my-feature

# beta for early testing
git checkout -b beta/my-feature
git push origin beta/my-feature

# alpha for experiments
git checkout -b alpha/my-experiment
git push origin alpha/my-experiment

# maintenance branch (created once after a major release)
git checkout v1.x.x-tag
git checkout -b 1.x
git push origin 1.x
```

## Commit types and version bumps

| Commit prefix | Bump | Example |
|---------------|------|---------|
| `feat:` | minor | `feat: add Discord notifier` |
| `fix:` | patch | `fix: resolve webhook URL path` |
| `perf:` | patch | `perf: reduce allocations in dispatcher` |
| `refactor:` | patch | `refactor: simplify CEL evaluator` |
| `feat!:` or `BREAKING CHANGE:` | major | `feat!: rename config field` |
| `docs:`, `chore:`, `ci:`, `style:`, `test:` | none | no release |

## What happens on each push

1. **`release` job** — runs `semantic-release`, computes the next version based on commits since the last release, creates the Git tag, generates `CHANGELOG.md`, and publishes the GitHub Release.
2. **`docker` job** — builds and pushes the container image to `ghcr.io/fabioluciano/tekton-events-relay`.
3. **`helm` job** — packages and pushes the Helm chart to `oci://ghcr.io/fabioluciano/charts/tekton-events-relay`.

Jobs 2 and 3 run in parallel and only when a new version was actually published.

## Docker tags per release type

| Release | Tags pushed |
|---------|-------------|
| `main` → `0.1.0` | `0.1.0`, `2.3`, `2`, `latest` |
| `preview/*` → `0.1.0-preview.1` | `0.1.0-preview.1`, `preview` |
| `beta/*` → `0.1.0-beta.1` | `0.1.0-beta.1`, `beta` |
| `alpha/*` → `0.1.0-alpha.1` | `0.1.0-alpha.1`, `alpha` |

The floating channel tag (`preview`, `beta`, `alpha`) always points to the latest pre-release in that channel — useful for staging environments that want to track the latest without updating the tag manually.

## No release is published when

- Commits since the last tag are only `docs:`, `chore:`, `ci:`, `style:`, or `test:`.
- The push is to a branch not listed in the release configuration.
