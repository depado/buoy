# Backends

buoy supports all [restic backends](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html):

- Local filesystem: `/backup`
- Amazon S3: `s3:s3.amazonaws.com/bucket` (pass `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION` when not using IAM roles)
- Backblaze B2: `b2:bucketname:/path`
- Azure Blob: `azure:container:/path`
- Google Cloud: `gs:bucket:/path`
- OpenStack Swift: `swift:container:/path` (auth via `OS_*` or `ST_*` variables; see below)
- SFTP: `sftp:user@host:/path`
- REST server: `rest:https://host:8000/`
- rclone: `rclone:remote:path` - requires `rclone.conf` mounted at `/root/.config/rclone/rclone.conf` and credentials handled by rclone, not restic env vars

Each container backs up to all configured repos simultaneously. Credentials are passed via standard restic environment variables or rclone config where applicable. Backend credentials must be present in the buoy process environment (for Compose, pass them with `env_file:`/`environment:`); `password` in a repo entry is the restic repository password, not the cloud provider password.

```yaml
restic:
  repos:
    local:
      url: /backup
    s3:
      url: s3:s3.amazonaws.com/my-bucket
      password: "s3-specific-password"
    b2:
      url: b2:my-bucket:/buoy
      password: "b2-specific-password"
```

### OpenStack Swift example

The repository URL is `swift:<container>:/<optional-path>`, not the Swift HTTP
endpoint. Authentication is configured with the standard Swift/OpenStack
environment variables (Keystone v2/v3 shown):

```yaml
restic:
  repos:
    swift:
      url: swift:my-container:/buoy
      password: "restic-repo-password"
```

```sh
OS_AUTH_URL=https://cloud.example.com:5000/v3
OS_REGION_NAME=RegionOne
OS_USERNAME=my-user
OS_PASSWORD=my-openstack-password
OS_PROJECT_NAME=my-project
OS_USER_DOMAIN_NAME=Default
OS_PROJECT_DOMAIN_NAME=Default
```

`OS_AUTH_URL` must include the API version path (`/v3`, or `/v2.0` for
Keystone v2). Without it restic fails with
`Can't find AuthVersion in AuthUrl - set explicitly`. For Keystone v1 use
`ST_AUTH`, `ST_USER` and `ST_KEY` instead.
