# Integrity

Integrity is a slim service for centrally managing and providing versioned,
verifiable skills across clients and agents.

## Available features

Version **0.0.3** is a technical preview: an informative, responsive web page,
read-only health/version/status endpoints, generated OpenAPI and a persistent
instance record. Skill/file management, login, publication, search, verified
content downloads, application CLI and MCP integration are **not implemented yet**.
No database or other application service is required by this version.

## Requirements

- Docker with Linux containers on `linux/amd64`; Compose is optional.
- An available local TCP port; examples use `127.0.0.1:8080`.
- Persistent storage accessible to the effective container user. A local Docker
  named volume is the simplest option; initialization needs writable storage
  supporting temporary files, hard links and atomic file creation.
- Access to GHCR to download the image. No GitHub login is needed for this image.

Examples assume a POSIX shell and a local Docker Engine. They operate only on the
named example resources. Choose different names/ports if these are already in use.

## Quick start

```sh
(
set -eu
trap 'result=$?; if [ "$result" -ne 0 ]; then printf "ERROR: Operation failed; inspect the preceding error.\n" >&2; fi' 0
docker pull --platform linux/amd64 ghcr.io/micpoda/integrity:0.0.3@sha256:8959b020129387b5138a5f18ea1f13d1231f2023163d6f2fd25815011eba488d
docker volume create integrity-demo-data
docker run -d --name integrity-demo --platform linux/amd64 \
  --restart unless-stopped --read-only --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --publish 127.0.0.1:8080:8000 \
  --mount type=volume,source=integrity-demo-data,target=/var/lib/integrity \
  ghcr.io/micpoda/integrity:0.0.3@sha256:8959b020129387b5138a5f18ea1f13d1231f2023163d6f2fd25815011eba488d
printf 'OK: Integrity started; open http://localhost:8080/ and check health.\n'
)
```

Open <http://localhost:8080/>. The image listens on port `8000`; `8080` is the
chosen host port. No hostname, TLS certificate or reverse proxy is required for
local use. The digest fixes the exact downloaded image independently of its tag.

## Docker Compose

Use this **instead of** the `docker run` example. Save as `compose.yaml` in a new
example directory; its separate named volume is retained across replacements.

```yaml
services:
  integrity:
    image: ghcr.io/micpoda/integrity:0.0.3@sha256:8959b020129387b5138a5f18ea1f13d1231f2023163d6f2fd25815011eba488d
    platform: linux/amd64
    ports:
      - "127.0.0.1:8080:8000"
    volumes:
      - integrity-data:/var/lib/integrity
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    restart: unless-stopped
volumes:
  integrity-data:
```

```sh
(
set -eu
trap 'result=$?; if [ "$result" -ne 0 ]; then printf "ERROR: Operation failed; inspect the preceding error.\n" >&2; fi' 0
docker compose up -d --wait --wait-timeout 60 integrity
printf 'OK: Integrity is healthy at http://localhost:8080/.\n'
)
```

The image supplies its own health check; do not override it unnecessarily.

## Configuration and persistent storage

| Environment variable | Image default | Meaning |
| --- | --- | --- |
| `INTEGRITY_DATA_DIR` | `/var/lib/integrity` | Container path containing `instance.json`; mount persistent storage here. |
| `INTEGRITY_LOG_LEVEL` | `INFO` | Application log level: `DEBUG`, `INFO`, `WARNING`, `ERROR` or `CRITICAL` (case-insensitive). |

For example, set `INTEGRITY_LOG_LEVEL=DEBUG` with `docker run --env` or Compose
`environment`. Neither variable is required when the image defaults are suitable.
Logs go to standard streams; no persistent log directory is configured by this version.

The image defaults to numeric **UID/GID `1000:1000`**, without root privileges.
An empty named volume is initialized using the image directory's permissions.
For a bind mount, supply an existing directory instead:
`--mount type=bind,source=ABSOLUTE_DATA_DIRECTORY,target=/var/lib/integrity`.
Replace the clearly marked placeholder with your actual directory.

What matters is effective access, not a particular host username, group or mode.
Initialization needs directory traversal/write access and the instance file must
remain readable. Ownership, group access or ACLs can provide this. Docker `--user`
(or Compose `user`) may select another non-root numeric UID/GID when it has access
to the mounted data and installed application. It need not have a name inside the
container. Preserve access to existing files when changing runtime identity.
Do not use privileged mode, a Docker socket mount or broad world-write permissions.

The instance record is created once at startup. Existing valid bytes, identifier
and creation time are retained across restarts/replacements. HTTP never writes or
repairs it. Invalid/unavailable startup storage causes an explicit startup failure.
Do not delete the record to conceal a permission or storage error.

## Interfaces and health

All paths are relative to the same application address:

| GET path | Meaning |
| --- | --- |
| `/` | Landing page and live status. |
| `/health` | Liveness: `200` with `{"status":"ok"}` while the process responds. |
| `/api/v1/version` | Application name and installed version. |
| `/api/v1/status` | Read-only application/storage status; `503` if the persistent record becomes unavailable, invalid or changed. |
| `/openapi.json` | Generated specification of the implemented API, without a manually maintained copy. |
| `/static/styles.css`, `/static/app.js` | Local frontend assets. |

Open <http://localhost:8080/openapi.json> for the specification. A healthy process
alone does not prove healthy storage: also check `/api/v1/status`. Interactive
CDN-backed API documentation is disabled; the frontend uses no external assets.

## Operations, update and rollback

For the Docker example:

```sh
(
set -eu
trap 'result=$?; if [ "$result" -ne 0 ]; then printf "ERROR: Operation failed; inspect the preceding error.\n" >&2; fi' 0
docker inspect --format '{{.State.Health.Status}}' integrity-demo
docker logs --tail 100 integrity-demo
printf 'OK: Health state and application logs retrieved.\n'
)
```

Use `docker stop integrity-demo`, `docker start integrity-demo` or
`docker restart integrity-demo` for the chosen operation. For Compose use
`docker compose stop integrity`, `docker compose start integrity` or
`docker compose restart integrity`; logs are `docker compose logs --tail 100 integrity`.
Restarting an existing container does not install a different image.

For an update, read the target version's compatibility information, back up data
and configuration, retain the previous image/reference, pull the approved new
version/digest and replace **only this application's** container with the same
mount/configuration. In Compose, change only `image`, run `docker compose config
--quiet`, then `docker compose up -d --no-deps --wait --wait-timeout 60 integrity`.
Check version, health, storage, API and web page afterwards. Keep published digests
explicit; do not assume any other version is compatible or available.

Rollback selects the retained previous image/digest and recreates the own container.
Use `--pull never --no-build` when relying on a retained local image. Restore data
only if required by that version's compatibility contract; never overwrite live
data blindly. No unrelated container, historical host snapshot or service count
is a precondition for Integrity. Do not remove persistent volumes during updates.

## Backup and recovery

Version 0.0.3 stores only the immutable `instance.json` probe. Stop the own container
for a conservative backup, preserve the complete data directory plus your Compose/
environment configuration, and start it again. Keep backups private and verify a
checksum. For the default named-volume Docker example, this uses the same published
image and Python's standard library, without another utility image:

```sh
(
  set -eu
  umask 077
  trap 'result=$?; if [ "$result" -ne 0 ]; then printf "ERROR: Backup failed; retain files and inspect.\n" >&2; fi' 0
  test ! -e integrity-data-backup.tar
  docker stop integrity-demo
  docker run --rm --pull never --network none --read-only --cap-drop ALL \
    --security-opt no-new-privileges:true \
    --mount type=volume,source=integrity-demo-data,target=/var/lib/integrity,readonly \
    --entrypoint /opt/venv/bin/python \
    ghcr.io/micpoda/integrity:0.0.3@sha256:8959b020129387b5138a5f18ea1f13d1231f2023163d6f2fd25815011eba488d \
    -I -B -c 'import sys,tarfile; t=tarfile.open(fileobj=sys.stdout.buffer,mode="w|"); t.add("/var/lib/integrity",arcname="data"); t.close()' \
    > integrity-data-backup.tar
  sha256sum integrity-data-backup.tar
  docker start integrity-demo
  printf 'OK: Private data archive created and container started; check health.\n'
)
```

For overridden runtime IDs, run the backup reader with equivalent effective read
access. Preserve numeric owners/modes and verify a trusted backup in an isolated
new directory/volume before a restore. Stop the application during restore, use a
compatible image, restore configuration and data access, then verify instance
identity/status. Never extract an untrusted archive over live data. The example
archives data only; separately retain your deployment configuration and checksum.

## Security and limitations

There is **no application authentication or authorization** in this preview.
Keep access restricted to trusted users/networks. The default examples bind only
to loopback. A reverse proxy is optional; if used, keep the backend private, apply
appropriate network/access controls and terminate TLS for remote use. No particular
proxy product, domain or certificate infrastructure is required.

Planned file integrity checks use SHA-256 over exact bytes. Hash equality does not
prove safe skill execution or authenticity against an administrator who can change
both content and recorded fingerprints. There is no tamper-proof or audit-proof
claim. Do not place credentials in URLs or share raw logs/configuration/backups.

License: **MIT**. The image includes the license at `/usr/share/integrity/LICENSE`.
