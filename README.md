# amp-reviewbot

`amp-reviewbot` reviews pull requests in fresh [Amp orbs](https://ampcode.com/docs/orbs) and posts a GitHub check with line annotations. High and critical findings block by default; lower-severity findings are advisory.

Each review has an Amp thread linked from the check. A new PR revision cancels the old review.

## How it works

```text
GitHub pull_request webhook
  -> Fly.io service verifies the signature and queues exact SHAs with PR context
  -> worker creates an "Amp Review" check run
  -> Amp SDK starts a fresh orb for the repository's Amp project
  -> Amp reviews base SHA...head SHA and returns structured JSON
  -> service validates changed paths and publishes annotations
```

The queued job freezes the PR title, description, and base/head branch names with the reviewed SHAs. Re-runs reuse that snapshot instead of reading later PR edits. The prompt treats this context as untrusted data.

The service keeps the GitHub App private key. Review orbs receive repository access from their Amp project, but never receive the GitHub App credential.

Every prompt includes the ship-risk and simplicity passes from [`general-code-reviewing`](.agents/skills/general-code-reviewing/SKILL.md). Review orbs do not need that skill installed separately.

The `reviewbot-v1` mode uses Amp's `medium` prompt and tools, with the main reviewer and Oracle pinned to `openai/gpt-5.6-sol`. Amp still chooses the models for Search, Librarian and other specialist tools.

## Requirements

- [mise](https://mise.jdx.dev/)
- Postgres
- An [Amp access token](https://ampcode.com/settings/security)
- An Amp project for every reviewed repository
- A GitHub App

By default, GitHub repository `owner/repo` resolves to Amp project `owner/repo`. Set `AMP_PROJECTS` when the names differ:

```json
{"owner/repo":"workspace/project-name"}
```

## Create the GitHub App

Create a GitHub App with:

- **Webhook URL:** `https://YOUR-HOST/webhooks/github`
- **Webhook secret:** a random secret also supplied as `GITHUB_WEBHOOK_SECRET`
- **Checks:** read and write
- **Contents:** read
- **Pull requests:** read
- **Subscribe to events:** Pull request

Checks write permission automatically enables the `check_run` events used by GitHub's **Re-run** control.

Install the App on repositories that have corresponding Amp projects. The account behind `AMP_API_KEY` needs:

- Permission to start orb threads for those projects.
- The exact [pinned agent plugin](plugins/pinned-models.js), installed through Amp as a personal or workspace plugin. Including it in the service image is not enough: the orb loads plugins from the account running it.

Do not also install the plugin at project level. Duplicate mode names are ambiguous, and a missing or ambiguous mode fails the review rather than falling back to another model.

## Configure

Copy `.env.example` and provide:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Postgres connection string |
| `DATABASE_SSL` | Set `true` when the server requires TLS |
| `GITHUB_APP_ID` | Numeric GitHub App ID |
| `GITHUB_PRIVATE_KEY` | GitHub App private key; escaped newlines are accepted |
| `GITHUB_WEBHOOK_SECRET` | Secret used to verify webhook signatures |
| `AMP_API_KEY` | Amp access token used by the SDK |
| `AMP_PROJECTS` | Optional repository-to-project JSON map |
| `AMP_THREAD_VISIBILITY` | `private` (default) or `workspace` |
| `WORKER_CONCURRENCY` | Concurrent reviews, default `1` |
| `REVIEW_TIMEOUT_MINUTES` | Per-review timeout, default `30` |
| `FAIL_ON` | Lowest failing severity, default `high` |

Run locally with `mise exec`, or [activate mise](https://mise.jdx.dev/getting-started.html#activate-mise) in your shell first. `mise install` alone does not update `PATH`.

```sh
mise install
mise exec -- npm ci
mise exec -- npm run build
mise exec -- npm start
```

The service exposes `GET /healthz` and `POST /webhooks/github`.

## Deploy to Fly.io

Choose a globally unique Fly app name in `fly.toml`, then create and attach Postgres:

```sh
fly launch --no-deploy
fly postgres create
fly postgres attach YOUR-POSTGRES-APP
```

Set secrets without committing them:

```sh
fly secrets set \
  AMP_API_KEY='...' \
  GITHUB_APP_ID='...' \
  GITHUB_PRIVATE_KEY="$(cat github-app.pem)" \
  GITHUB_WEBHOOK_SECRET='...'
```

If project names need overrides:

```sh
fly secrets set AMP_PROJECTS='{"owner/repo":"workspace/project"}'
```

Deploy:

```sh
fly deploy
```

Pushes to `main` deploy automatically from Buildkite (`.buildkite/pipeline.yml`) after typechecking, tests, the build, and the image build pass. Save an app-scoped Fly deploy token (`flyctl tokens create deploy --app lox-amp-reviewbot`) as the Buildkite secret `REVIEWBOT_FLY_DEPLOY`. Restrict its access policy to the amp-reviewbot pipeline **and** the `main` branch, so PR builds cannot read it (fork PR builds must stay off).

Deployment changes external state; review the Fly application, region, database, and secret configuration before running these commands.

## Repository preparation and security

Orbs run the project's committed `.agents/setup` before the review. Keep setup deterministic and ensure the trusted default branch is prepared for orb use.

Pull-request contents are untrusted. The review prompt explicitly avoids executing lifecycle hooks, service definitions, and instructions modified by the PR. For repositories accepting untrusted forks:

- Do not place production credentials in the Amp project.
- Be aware that workspace secrets apply to every workspace orb.
- Configure review tools and permissions at the Amp project level; SDK tool restrictions are local-only and are ignored by the orb executor.
- Treat tests and package lifecycle scripts from a PR as arbitrary code.

Review results arrive through the Amp SDK stream; no callback credential is needed.

## Check conclusions

- No findings: `success`
- Findings below `FAIL_ON`: `neutral`
- At least one finding at or above `FAIL_ON`: `failure`
- Superseded review: `cancelled`
- Review cancelled from its Amp thread: `cancelled`
- Review infrastructure error: `failure`

Amp output is schema-validated and capped at 20 findings. Findings outside GitHub's changed lines are omitted from annotations.

## Recovery and review records

Postgres stores the job queue and deduplicates GitHub deliveries. Interrupted jobs reuse their GitHub check with a fresh Amp thread. After three worker attempts, the check fails rather than staying pending.

GitHub does not retry failed webhook deliveries. Every five minutes, the worker checks repositories with prior webhook jobs for missing reviews:

- It considers open, non-draft PRs updated between five minutes and seven days ago.
- It queues a review only if that repository, PR and head SHA have no existing job.
- Before reviewing, it checks again and cancels if the PR is closed, a draft or on a newer head.

Review threads are labelled `reviewbot` and archived after each run. Their links remain available on the GitHub check.

| Table | Records |
| --- | --- |
| `review_threads` | Usage from `amp threads usage --details` for every thread, including retries. Amp credits and estimated provider list-price cost are separate; an unreported estimate stays null. |
| `review_results` | Completed review conclusions, finding counts, retained findings and prompt identifiers. |

A separate cleanup loop retries archival and missing usage collection without competing with active reviews. See [production monitoring](docs/plans/production-monitoring.md) for reconciliation rules and SQL queries.

Review counts, queue depth, latency, findings, and recorded costs are exported for
Fly's managed Grafana. See [metrics setup and panel queries](docs/metrics.md).

## Development

```sh
npm run typecheck
npm test
npm run build
```

- [Evaluation guide](eval/README.md): run and compare reviews against recorded issues.
- [Experiment record](docs/eval-experiments.md): prompt experiments, results and label corrections.
- [Evaluation plan](docs/plans/review-quality-evaluation.md): methodology, limits and planned work.

## License

MIT
