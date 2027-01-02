# Configuration

## Default config file

```yaml
log:
  level: info
  format: json
  source: false
  color: auto

daemon:
  concurrency: 2
  default_schedule: ""
  default_retention: "keep-within:7d,keep-daily:7,keep-weekly:4,keep-monthly:6,keep-yearly:3"
  resync_interval: "5m"
  exec_timeout: "5m"
  health_wait_timeout: "5m"
  backup_timeout: "1h"
  maintenance_timeout: "6h"
  repo_timeout: "30m"
  check_schedule: "@weekly"
  prune_schedule: "@weekly"
  db_path: "./buoy.db"

docker:
  host: unix:///var/run/docker.sock

restic:
  binary_path: restic
  password: ""
  compression: auto
  repos:
    local:
      url: /backup
      timeout: 30m
      require_existing: false  # true = never run restic init on this repo

api:
  enabled: true
  host: "0.0.0.0"
  port: 8080
  token: ""

notify:
  urls: []
  level: error
```

## Password

buoy supports three password levels for maximum flexibility:

| Level         | Source                                                                           | Priority                                     |
| ------------- | -------------------------------------------------------------------------------- | -------------------------------------------- |
| Global fallback | `restic.password` config / `BUOY_RESTIC_PASSWORD` env / `--restic.password` flag | Lowest - used when nothing else is set       |
| Per-repo      | `password` field on each named repo                                              | Middle - overrides the global fallback       |
| Per-container | `buoy.password` Docker label                                                     | Highest - overrides both per-repo and global |

buoy passes all passwords to restic via a temporary `--password-file` rather than the `RESTIC_PASSWORD` environment variable.

### Env var format for named repos

```sh
BUOY_RESTIC_REPO_LOCAL_URL=/backup
BUOY_RESTIC_REPO_LOCAL_PASSWORD=local-password
BUOY_RESTIC_REPO_S3_URL=s3:https://mybucket/backups
BUOY_RESTIC_REPO_S3_PASSWORD=s3-password
```

Repo names must match `[a-zA-Z0-9][a-zA-Z0-9_-]*`.

Environment variables can also fill in missing `url` and `password` fields for
a repo declared in the YAML config, while non-empty YAML fields keep
precedence. This lets you keep non-secret options such as `timeout` in the
config and inject credentials from the environment:

```yaml
restic:
  repos:
    leafcloud:
      timeout: "30m"
```

```sh
BUOY_RESTIC_REPO_LEAFCLOUD_URL=swift:my-container:/buoy
BUOY_RESTIC_REPO_LEAFCLOUD_PASSWORD=restic-repo-password
```

Make sure those variables reach the **buoy container** (for example via
`env_file:` or `environment:` in Compose). A `.env` file next to
`compose.yaml` is only used by Compose for variable substitution unless it is
referenced explicitly.

Backend-specific credentials (for example `AWS_*` for S3 or `OS_*`/`ST_*` for
OpenStack Swift) are inherited from the buoy process environment as well. The
per-repo `password` is always the restic repository password, not a cloud
provider password.

### Existing repositories only

`require_existing: true` disables automatic `restic init` for that repo. Use
it for destinations that are provisioned outside buoy (network shares,
removable media): if the repo is missing — for example because the share is
not mounted — the backup fails instead of creating a fresh local repository.
Create the repo once with `restic init` before letting buoy use it.

buoy does not verify that the path is the intended filesystem (there is no
mountpoint or device-id check), so a writable directory at the same path is
still accepted if it already contains a valid repo.

### Per-container override

```yaml
services:
  app:
    labels:
      buoy.enabled: "true"
      buoy.password: "${APP_RESTIC_PASSWORD}"
```

This overrides all repo-level and global passwords for that container.

## Hooks

Pre-backup hooks (`buoy.hook.pre.cmd`, `buoy.hook.pre.exec`) abort the backup for that container when they fail or are skipped: the container is not stopped, no snapshot is taken, no retention is applied, and a failure is reported; post-backup hooks (`buoy.hook.post.cmd`, `buoy.hook.post.exec`) run after the container restarts, and a failure there is reported without discarding the snapshot.

## Notifications

buoy can send failure notifications via [shoutrrr](https://github.com/nicholas-fedor/shoutrrr), supporting 50+ services including Slack, Discord, Telegram, email, and Gotify. Configure one or more shoutrrr URLs and set the notification level:

- `error` - notify on backup failures only (default)
- `all` - notify on all backup events
- `none` - disable notifications (or omit config)

Each URL encodes both the service and its credentials. Examples:

| Service      | URL format                                                                     |
| ------------ | ------------------------------------------------------------------------------ |
| Slack        | `slack://hook:tokenA-tokenB-tokenC@webhook`                                    |
| Discord      | `discord://token@channel`                                                      |
| Telegram     | `telegram://token@telegram?chats=@channel`                                     |
| Gotify       | `gotify://host:port/token`                                                     |
| Email (SMTP) | `smtp://user:pass@host:port/?from=sender@example.com&to=recipient@example.com` |

See [shoutrrr's documentation](https://containrrr.dev/shoutrrr/latest/services/overview/) for the full list of services and URL formats.

> [!NOTE]
> Notifications are best-effort - a failure logs a warning but never blocks or fails a backup.

## Periodic Repository Check

buoy can periodically verify the structural integrity of all restic repositories with `restic check`. This is a lightweight verification that reads the repository index and ensures all pack files are referenced correctly.

Configure via `daemon.check_schedule` (default: `@weekly`). Set to `""` to disable.

```yaml
daemon:
  check_schedule: "@weekly"
```

When the check runs, buoy reads known repositories from its persistent state database (`buoy.db`). Failures are logged and optionally trigger notifications. This is a structural check only - it does not read pack file data (use the CLI or API for `restic check --read-data` if needed).

## Periodic Repository Prune

`restic forget` runs after every backup, but `restic prune` is expensive (it scans the whole repository and repacks data) and locks the repository. Instead of pruning after every backup, buoy runs it on a dedicated schedule via `daemon.prune_schedule` (default: `@weekly`). Set to `""` to disable.

Each `restic forget` call is bounded by `daemon.repo_timeout` (or `restic.repos.<name>.timeout`, or the `buoy.repo-timeout` container label) within the backup cycle, so one unresponsive backend cannot consume the whole `daemon.backup_timeout` and starve the remaining repos. When less than 10s of the cycle remains, the remaining repos are skipped and reported once.

```yaml
daemon:
  prune_schedule: "@weekly"
```

If `prune_schedule` and `check_schedule` are identical, buoy merges them into a single maintenance job that prunes first and then checks (matching the restic recommendation to run `check` after `prune`). Otherwise they run as independent jobs.

Both jobs are bounded by `daemon.maintenance_timeout` (default `6h`, `0` to disable). Each repo call within a job gets its own budget from `daemon.repo_timeout` (or `restic.repos.<name>.timeout`), inherited from the maintenance window (the shorter wins). When less than 10s of the window remains, no new repo is started: the job stops and reports a single "budget exhausted, skipped N repos" failure instead of a waterfall of timeout errors.

## State Persistence

buoy maintains a [bbolt](https://github.com/etcd-io/bbolt) database at the path configured by `daemon.db_path` (default `./buoy.db`). This database tracks every repository buoy has ever managed: when it was created, when it was last backed up, and whether the associated container still exists.

This enables:

- **Orphaned repo detection**: repos belonging to removed containers are tracked rather than forgotten, so you can still run retention, integrity checks, or manually clean them up
- **Cross-restart awareness**: the repository list survives daemon restarts

The database is a single file. Mount a volume or bind mount at the directory containing it to persist state across container recreates.

## OpenTelemetry

buoy can export traces, metrics, and logs to OTLP-compatible backends. See **[OpenTelemetry](otel.md)**.

## HTTP API

buoy exposes a read/write HTTP API on `api.host:api.port` (default `0.0.0.0:8080`) for querying and operating on repositories. Authentication is via a Bearer token (`api.token`); when the token is empty, no authentication is required.

| Method | Path                   | Description                                                             |
| ------ | ---------------------- | ----------------------------------------------------------------------- |
| `GET`  | `/api/v1/health`       | Health check (no auth)                                                  |
| `GET`  | `/api/v1/scheduled`    | List currently scheduled backups                                        |
| `GET`  | `/api/v1/repos`        | List all known repos. `?orphaned=true` to show only orphaned.           |
| `GET`  | `/api/v1/repos/check`  | Run `restic check` on all repos. `?read-data=true` for full check.      |
| `GET`  | `/api/v1/repos/stats`  | Aggregate `restic stats` across all repos.                              |
| `POST` | `/api/v1/repos/unlock` | Unlock all repos.                                                       |
| `POST` | `/api/v1/repos/forget` | Run `restic forget` with `?retention=keep-daily:7,...`.                 |
| `POST` | `/api/v1/repos/prune`  | Run `restic prune` on all repos.                                        |
| `POST` | `/api/v1/backup`       | Trigger backup. `?all=true`, `?project=<name>`, or `?container=<name>`. |

Connect to the API from a local or remote buoy CLI, or use it as the backend for a dashboard/aggregator.
