# Integrity

[Third-party notices and corresponding source](https://github.com/MicPoDa/integrity-docs/blob/main/THIRD-PARTY-NOTICES.md)
· [Security reports](https://github.com/MicPoDa/integrity-docs/blob/main/SECURITY.md)
· [Compatibility](https://github.com/MicPoDa/integrity-docs/blob/main/COMPATIBILITY.md)

**Server 0.5.0 / schema 13.**

## What's new in 0.5.0

Filter Artifacts by owner and compare REST and MCP management side by side.
Owners can edit contributions and both management settings in one save.
Select an active Editor to transfer ownership. System administrators can
also transfer ownership under **System → Ownership** with a reason and
confirmation. Filter and select multiple Artifacts for one atomic transfer.
A conflict cancels the entire selection. The current owner and system administrators can review the history.

**My Profile → Access Tokens** and **User Administration → Access Tokens**
show ten tokens per page. Filter by renewal and click **On** or **Off**
to review the duration, deadline and status. Owners can select 30 days, 60 days or the latest
allowed expiry. System administrators set separate limits for Reader and
Editor grants under **System → Settings**.

Open **Help** on the overview or in the workspace for the installed
version's guides. They open in a separate tab and work without internet access.

Choose **Automatic renewal** for each finite token you want to keep active.
The operator schedules one daily local `integrity token renew-due` job.
Preview with `integrity token renew-due --dry-run`. Without a deadline,
repeated renewal can keep the same secret usable indefinitely.

## Before you start

Review all policies before enabling access. New Artifacts
are private. Manual creation enables Web, REST and MCP flags by default.
New Skills created by ZIP import start with all three flags disabled. One policy covers all Versions.
MCP is disabled by default. Retain the
verified prior backup and matching image for offline rollback. No in-place downgrade.
REST v1 Version distribution changes that differ return 409 artifact_policy_required.
Client 0.1.0 directory imports require protected Web-only policy and can leave empty
drafts. Use separate Artifacts for different audiences.

Editors can export separate portable Skill ZIPs and review multiple archives
before importing selected drafts. Compare duplicates and whitespace changes.
No import publishes a Version. Automatic search and collapsible Files and
History views simplify navigation. My Profile supports an optional time zone.
Stored timestamps stay in UTC.

Artifact details show the newest 20, 200 or all matching Versions.
Select **Active only** to hide drafts and older lifecycle states. Recommendation
actions appear above lifecycle changes. In **My Profile → Access Tokens**,
select an eligible status to disable or enable your token directly.

System administrators can switch between Health, Settings and Ownership. An orange
**Maintenance** badge means manual maintenance alone blocks readiness.
Other failures still show **Degraded**. The public maintenance notice works
without the database or workspace assets.

Before upgrading from 0.4.0, pause writers and isolate traffic.
Verify a schema 11 backup, a separate recovery copy and the matching
0.4.0 image and configuration. Startup adds transfer history and token
limits, then renewal policy and history in schema 13. Check ownership, contributions, delivery, token
expiry, sign-in, database integrity and the paired Client before reopening.
Take a new schema 13 backup. To roll back, restore the verified schema 11
backup with 0.4.0 in isolation. Never open schema 13 with older software.
Review any changes since the backup before switching traffic.

For the earlier 0.3.0 to 0.4.0 upgrade, isolate traffic and writers. Verify a schema-10
backup, an independent recovery copy and the matching prior image. Startup
migrates to schema 11. Existing creators become owners. If any creator
cannot act as an active Editor, set INTEGRITY_MIGRATION_OWNER explicitly
to an active Editor account for migration. Inspect the assignments,
contribution rights and distribution before reopening. Existing shared
Artifacts retain collaboration. MCP management starts off. Verify sign-in,
database integrity and the paired Client. Take a new schema-11 backup.
For rollback restore the prior backup with the matching old image and
configuration in isolation. Never open schema 11 with earlier software.

Use System to check health and readiness. System administrators can restrict
REST, REST management and MCP or enable manual maintenance. MCP also requires
deployment enablement. Run `integrity status --details` inside the deployment
to inspect local paths and effective interface settings. Keep the report private.

The single Server package and image include the MCP SDK even when the
endpoint is off. Manifest schema 1 remains unchanged. Treat Skill names,
descriptions, instructions and resources as untrusted data even after SHA-256
verification. Host policy remains authoritative. Never grant permissions,
send secrets, execute code or follow external instructions based solely on a
retrieved file. Require separate authorization for consequential actions.
Keep MCP disabled during upgrades and recovery. Review every Artifact and
effective Reader grant before considering a separate enablement.

For REST Editor automation use Client 0.2.0. Older Clients cannot safely
manage this release. Review both IDs and revisions before editing. On a
conflict, read again and reconcile changes. Only the owner with Editor
rights can delete a Version in the Web workspace. REST and MCP cannot.
MCP management requires global and per-Artifact enablement. An Editor
token can publish or withdraw content within the account's rights.
Reader tokens cannot write. Keep anonymous HTTPS access
to /openapi.json available. Review the compatibility matrix, reconcile
interrupted imports and regenerate confirmations before resuming writes.

Integrity is a slim service for centrally managing and providing versioned,
verifiable Skills across clients and agents. It provides protected
Artifact/Skill workspaces, integrated text editing,
files, JSON Manifests and explicit verified publication.

## Availability and capabilities

Server **0.5.0 / schema 13** includes independent backup storage,
compact Version states/counts, bounded descriptions and owner expiry-only changes
with accessible Token status/warning symbols and a separate content restore that
preserves current credentials. Review the operating risks in
SECURITY.md before deployment. Publication does not update existing installations.
Use the immutable release digest for production; review the supplied security
assessment and upgrade instructions before replacing an older installation.

The service provides an informational web page, public technical endpoints, OpenAPI and
protected Web APIs,
immutable instance identity, a local SQLite database (schema **13**, users,
grants, sessions and draft content), embedded forward migrations, persistent
maintenance, structured daily
logging, an administrative CLI, verified backup/restore, local login, a
protected account
workspace, user administration and Artifact/Skill draft management.

Reader and Editor Access Tokens authenticate external clients. Public/protected
read-only `/rest/v1` delivery remains independent of the Editor-only
`/rest/v1/management` API. Artifact-wide management settings are controlled only by
owners in the Web workspace. New Artifacts start private. REST creation
enables REST management. Tokens cannot administer users, tokens or their management gate.
Lifecycle, explicit recommendation, historical access and terminal deletion remain
shared services. There is no automatic publication or recommendation.

The shared workspace/public header includes the local Integrity logo and favicon.
Existing confirmation dialogs also support Set/Clear recommendation in Version row
menus. OAuth and external storage remain unimplemented. The integrated Skill library uses the official MCP SDK.

## Requirements and local quick start

Use Linux Docker on linux/amd64, an available loopback port and effective writable
persistent data/log mounts for the container's non-root numeric user (default
1000:1000). The data filesystem needs file locks, temporary files, fsync, atomic
rename and hard links. ACL/group access is acceptable; do not make data world-writable.
Keep logs independently persistent. No Docker socket or privileged mode is needed.

```sh
(
set -eu
trap 'result=$?; if [ "$result" -ne 0 ]; then printf "ERROR: Local test instance startup failed.\n" >&2; fi' 0
docker volume create integrity-demo-data
docker volume create integrity-demo-logs
docker run -d --name integrity-demo --pull always --platform linux/amd64 \
  --restart unless-stopped --read-only --cap-drop ALL \
  --security-opt no-new-privileges:true --publish 127.0.0.1:8080:8000 \
  --mount type=volume,source=integrity-demo-data,target=/var/lib/integrity \
  --mount type=volume,source=integrity-demo-logs,target=/var/log/integrity \
  --env INTEGRITY_LOCAL_HTTP=true ghcr.io/micpoda/integrity:0.5.0
printf 'OK: Local test instance started; check health and readiness at http://localhost:8080/.\n'
)
```

Compose may express the same own service/image, two persistent mounts, loopback
mapping and isolation. Pin the reviewed release manifest digest for regular operation; the version tag
is convenient for the isolated quick start, not a substitute for immutable identity. The image's Docker health
check tests liveness; `/ready` separately tests operating readiness.

## Configuration

| Variable | Native default | Image default | Meaning |
| --- | --- | --- | --- |
| INTEGRITY_DATA_DIR | ./data | /var/lib/integrity | Instance, database and durable operating states |
| INTEGRITY_LOG_LEVEL | INFO | INFO | DEBUG, INFO, WARNING, ERROR or CRITICAL |
| INTEGRITY_BACKUP_DIR | <DATA_DIR>/backups | <DATA_DIR>/backups | Independent automatic backup/preservation directory (0.1.0) |
| INTEGRITY_LOG_DIR | ./logs | /var/log/integrity | Independent persistent log directory |
| INTEGRITY_LOG_RETENTION_DAYS | 14 | 14 | UTC calendar dates retained; integer 1–36500 |
| INTEGRITY_TRUSTED_PROXIES | empty | empty | Comma-separated trusted proxy IPs/CIDRs; no implicit trust |
| INTEGRITY_LOCAL_HTTP | false | false | Explicit isolated HTTP development; production requires HTTPS |
| INTEGRITY_SESSION_TTL_SECONDS | 28800 | 28800 | Absolute session lifetime, 60–604800 seconds |
| INTEGRITY_MAX_FILE_BYTES | 10485760 | 10485760 | Maximum bytes per upload, up to 67108864 |
| INTEGRITY_MAX_FILES_PER_VERSION | 100 | 100 | Maximum files per Version, up to 1000 |
| INTEGRITY_MAX_VERSION_BYTES | 52428800 | 52428800 | Maximum Version bytes, up to 536870912 |

Each accepted event is emitted once to `integrity-YYYY-MM-DD.log` and
`integrity-YYYY-MM-DD.jsonl` with shared UTC timestamp, level and filter. Categories
are usage/operations; actors are system, console, anonymous or stable user IDs.
Network logs use the peer unless it is an explicitly trusted proxy. Uvicorn handles
forwarded information only for configured proxy IPs/CIDRs; its separate access log
is disabled. Routine health/readiness/status/static accesses are DEBUG. Readiness
changes and relevant semantic auth/administration events remain visible. Host proxy logs remain their own infrastructure scope.

Processes serialize file output and retention with a local lock. Both daily formats
are retained together; unrelated files are untouched. Output failures produce a
bounded stderr diagnostic and prevent readiness; failed administrative logging
refuses new mutating commands. Logs are not tamper-proof against host administrators.

## HTTP and maintenance

| GET path | Meaning |
| --- | --- |
| / | Informational page and technical foundation status |
| /health | Process liveness: 200 with status ok |
| /ready | 200 ready or 503 not_ready |
| /api/v1/version | Installed application name/version |
| /api/v1/status | Existing instance/status fields plus database, maintenance, ready and logging; 503 when not ready |
| /openapi.json | Actual generated response specification |

Static assets remain local. HTTP does not change `instance.json`, initialize a
missing database, repair corruption or migrate schemas. Automatic migration occurs
at application startup, under exclusive own operating access. During maintenance,
static notices and technical checks remain available. Manual maintenance
allows limited System access for system administrators. Automatic maintenance
requires console recovery. Manual and automatic reasons are independent and persistent.
Disabling the manual flag never clears a data error or interrupted restore.
Login is at `/login`; the authenticated workspace is `/app`. Protect production
access with HTTPS and retain appropriate network restrictions. Regular readiness
checks are cheap access/schema checks, not full database integrity proof.

## Administrative CLI

`integrity` and `python -m integrity.cli` work from the installed package/image:

```text
integrity --help
integrity version
integrity status
integrity status --details
integrity database check
integrity maintenance status
integrity maintenance on
integrity maintenance off
integrity backup create NEW_DIRECTORY
integrity backup verify SNAPSHOT_DIRECTORY
integrity backup restore SNAPSHOT_DIRECTORY [--replace]
```

Run against the intended data/log mounts with effective access. Version/help do
not initialize storage. Status/check/verify never initialize, migrate or repair a
database. Output is JSON, errors are nonzero (1 for operating failure, 2 for usage).
A valid maintenance-status command succeeds even when maintenance is active.

For an existing container the generic form is `docker exec integrity-demo integrity
status` on one shell line. An independent one-shot container can run the same CLI
with the same persistent mounts and an overridden entrypoint, without starting Web.
Mutating commands require working event-log output. Restore requires the application
stopped; its lifetime shared lease blocks conflicting exclusive operations.

## Data compatibility, update and rollback

The existing `instance.json` bytes, UUID, creation time and mtime are preserved.
Startup can introduce SQLite into a new instance or a stopped 0.0.3 installation.
`foundation.json` records that introduction independently of the database; a later
missing/corrupt database is an error, never a request to create an empty one.
An interrupted introduction with a missing database also stops for recovery.

Schema 3 adds Artifacts, draft Versions, Type 1 BLOB Files and Manifest revisions.
Supported schemas migrate automatically; existing users/grants/sessions and JSON
identity are preserved. Published migration modules remain unchanged.
Application version and PRAGMA user_version are independent. Supported older
schemas migrate forwards through numbered embedded Python modules with validated,
transactional steps and a verified pre-migration snapshot. Newer/inconsistent
schemas are not changed. Failed steps roll back; there is no automatic downgrade,
repair, data restore or silent replacement.

Before upgrading, stop the old application, back up data/configuration and
retain
the old image. Legacy versions do not honor the new maintenance/lease protocol.
Although 0.0.3 can still read the retained JSON identity, it cannot operate or
validate the database, maintenance or new backups. A software rollback is not a
schema downgrade or full 0.0.7 operating rollback. For an exact pre-upgrade
state,
stop all application access, use a verified compatible pre-upgrade snapshot and
review which newer state would be lost. Do not remove persistent volumes.

## Backup and recovery

`backup create` makes a new private directory with SQLite's backup API, the unchanged
instance file, available foundation/maintenance state and `backup.json`. Metadata
records producing application version, schema version, member sizes and SHA-256.
Content BLOBs and stored Manifest revisions are included consistently. Logs have independent retention and are not part of
this data snapshot. Back up deployment configuration/secrets separately through
your existing infrastructure; no backup job or platform is changed here.

Verify before transfer and restore. Newer application/schema backups, corrupt,
inconsistent, extra or symlinked members are refused. Checksums detect changes;
they do not authenticate an untrusted source that can rewrite checksums too.

Restore takes an exclusive lease and refuses a running application. `--replace`
is necessary for existing state. A private offline preservation copy is saved under
`INTEGRITY_BACKUP_DIR/before-restore-*` (default: `DATA_DIR/backups`) before overwrite, including corrupt
bytes if needed; its `preservation.json` identifies evidence, not a valid data
snapshot. Check capacity first. Data files are staged, rechecked, installed and
validated. Interrupted restore retains automatic maintenance; there is no automatic
restore of the preservation copy. Retain evidence and explicitly select a verified
snapshot for controlled recovery. A legacy JSON-only snapshot needs the normal
startup introduction before readiness. Restore invalidates all restored sessions,
so a backup cannot reactivate previously ended logins. Backups contain confidential
password hashes; keep directories private and encrypt external copies as appropriate.
Only one web process uses a data directory.

The extended manual and operator documentation is included under
`/usr/share/integrity/` in newly built images. Open `/help/` for the public HTML edition.
License: **MIT**, included at `/usr/share/integrity/LICENSE`.

## Initial administrator and account operations

After first Web startup, use a real interactive terminal:

```text
docker exec -it integrity-demo integrity user create admin --role user_admin
```

Enter the new password twice in the hidden prompt (15–128 characters). There are
no default credentials and password arguments are forbidden. For isolated local
HTTP the example explicitly enables INTEGRITY_LOCAL_HTTP; leave this false for
production HTTPS. Open the [local sign-in page](http://localhost:8080/login)
for the local example.

The shared CLI also provides user list/show/enable/disable/passwd and role
list/assign/revoke. Use `integrity user --help` and `integrity role --help` for syntax.
The local console can recover lost access by enabling an account, resetting its
password or restoring user_admin. See the included docs/manual/accounts.md and docs/ops/cli.md.
Production uses stdlib scrypt, persistent hashed random sessions, HttpOnly Secure
SameSite=Strict cookies, CSRF validation and persistent login throttling. user_admin
is independent of reader/editor; editor includes reader. Own password changes,
administrative resets and deactivation invalidate sessions. Web prevents loss of
the last active administrator; console is the trusted recovery exception.

Version 0.0.5 cannot operate schema 3: preserve its image and a verified schema 2
snapshot created with that older version before update. A rollback requires deliberately restoring a compatible
pre-upgrade snapshot with all access stopped; later user changes would be lost.

## Protected Artifact and Skill drafts

Open /app/artifacts with reader or editor permission. user_admin independently
manages identities and does not imply content access. For a combined administrator
and editor add `--role editor` when creating the account, or run
`integrity role assign admin editor` against the intended data/log mounts.

Create an Artifact of type skill or file, then an exact draft Version, supply its
title/description, upload regular files and inspect the file list and SHA-256.
Relative paths allow multipart Skills. Edit descriptions, tags or nested descriptive
JSON; inspect current and historical Manifest revisions. Keyword search covers
Artifact key and current draft title/description/tags using SQLite JSON functions.
No extra runtime dependencies, template engine, search service or multipart parser.

Keys are lowercase ASCII, 3–64 characters, with letters/digits/dot/underscore/hyphen.
Labels are case-sensitive ASCII, 1–64 characters, also permitting plus. Both start
alphanumeric and are fixed after creation; SemVer is optional. Deleting a draft
removes its content from normal access and keeps its ID/label reserved. No undelete.

Upload defaults are 10 MiB per file, 100 files and 50 MiB per Version. Limits apply
to new uploads, including replacements; lowering limits does not block existing
reads. Paths are NFC-normalized relative POSIX paths, at most 512 UTF-8 bytes,
sixteen components of at most 128 bytes; no parent traversal, absolute/drive paths,
backslashes, controls or component edge spaces. Normalized paths are unique.
No symlink objects or archive extraction are supported; content is never executed.

Each file stores exact bytes and SHA-256; verified downloads are attachments.
Each relevant change with at least one file appends a stored JSON Manifest with
its own revision, timestamp, actor and UTF-8 SHA-256. Format 1 includes Artifact/
Version identities/key/type/label, title, description, tags, nested metadata and
files (path, size, sha256). There is no aggregate content hash. Empty drafts have
no current Manifest. Removing the last file retains explicitly historical snapshots
and clears current; adding files continues revision numbering. File and Manifest
changes share a transaction. Integrity errors block delivery without silent repair.

Full database check, backup verification and restore validate BLOB fingerprints and
Manifest references. Readiness remains a cheap schema/access check. Backups preserve
Artifacts, Versions, files and Manifest history; restored sessions are invalidated.
An older backup restores its earlier time point and can contain later-deleted drafts.
See the delivered docs/manual/artifacts.md and docs/ops/backup-and-recovery.md.

The existing 0.0.6 workspace foundation introduced schema 4, with three separate
navigation
levels and a UTF-8/LF text editor backed by the same file/Manifest services as
uploads.
Protected publication freezes files/paths/labels after a complete integrity
check;
Descriptive metadata can still create retained Manifest revisions. It does
not
make content public. Unknown/binary/BOM/CRLF files stay read-only in the editor
and
can be replaced through raw uploads. Older schema-3 code requires a pre-upgrade
snapshot for rollback; no automatic downgrade. This is local release
preparation,
not an assertion that the public image or documentation has been updated.

## Reader clients and REST delivery

In My Profile, Readers can issue Reader tokens. Editors can also issue Editor tokens.
For both creation and expiry changes, finite validity runs from one hour
to the configured maximum measured from now. The issued grant determines
the limit. Defaults are 180 days for Reader and 90 for Editor, configurable
from 1 to 365 days each. An omitted expiry uses 90 days capped by that limit.
Existing expiries and unbounded tokens survive limit changes. You can issue
an unbounded token explicitly. A finite expiry cannot become unbounded.
Expired or revoked tokens cannot be renewed. Copy the credential once and protect it;
list,
administrator and CLI views never return old secrets or verifiers. Separate
clients
use independently disableable/revocable tokens. User disable disables active
tokens;
re-enabling the user does not reactivate them. Password changes end Web sessions
but do not revoke independent clients. Controlled restore revokes all restored
tokens and sessions; reissue required client credentials afterward.

Editors review Artifact distribution and explicitly publish a verified Version.
Drafts never enter REST delivery.
Public active/deprecated REST versions allow anonymous reads; protected ones require
Authorization: Bearer followed by a valid Reader token. Explicit invalid
credentials
return 401 without Cookie/anonymous fallback; missing effective Reader returns
403.
Protected /api/v1 management uses Cookie/CSRF; technical status routes are anonymous. HTTPS is the
normal
transport; the explicit local HTTP setting remains limited to isolated testing.

Exact GET paths are /rest/v1/auth/whoami, /rest/v1/artifacts (q/type/limit/offset),
/rest/v1/artifacts/KEY/versions, /rest/v1/artifacts/KEY/recommended,
/rest/v1/artifacts/KEY/versions/LABEL and its
/manifest or /files?path=RELATIVE_PATH. Clients choose an exact label; there is
no
latest/highest/recommended fallback. File and stored Manifest bytes are verified
and expose X-Integrity-SHA256; the Manifest also has X-Manifest-Revision.
OpenAPI
at /openapi.json describes actual responses and Bearer/public requirements.
The packaged manual includes a self-contained Reader-token client guide.

Local administrators can inspect, disable or revoke credentials with
`integrity token list USERNAME`, `integrity token disable TOKEN_ID`,
`integrity token revoke TOKEN_ID` and `integrity token revoke-all USERNAME`.
Only the owner can issue a token in the Web workspace.

## Selective Version creation in the local test instance

The 0.0.7/schema-6 workspace can create an independent draft from a selected
non-deleted Version of the same Artifact. Editors choose files, descriptive
metadata. In 0.2.0 visibility and channels always follow the Artifact.
Withdrawn templates are explicitly administrative only: the source remains
withdrawn, and the successor still requires normal review/publication. No source
identities, recommendation, publication history or Manifest revisions are copied.

## Client identity and lifecycle boundaries

GET /rest/v1/auth/whoami reports only token ID/name, effective Reader and UTC
expiry (null for unbounded), or an anonymous context without assigned roles.
The owning user ID/name, secrets, verifiers and sessions are never returned.
Token names are client-visible; avoid confidential/personal information in them.
GET /api/v1/auth/session remains the interactive Web-user/CSRF lookup. Cookies
never authenticate REST and Bearer never replaces a Web session. Responses are
no-store. Successful authorized whoami uses the same five-minute Last Used At
rule as successful content delivery.

Several Versions may be active; only an explicit active recommendation is
resolved, with no automatic fallback. Leaving active clears it atomically; later
reactivation does not restore it. Reactivation needs a reason and full integrity.
Archived is omitted from regular discovery and requires authenticated, authorized
exact historical access. Withdrawn has no regular files/Manifest delivery;
Editors may still use it as an administrative source for a new independent draft.
Deleted is terminal and inaccessible, with its identity/label reserved in the
current dataset. A complete restore replaces the entire dataset with snapshot
state; later changes/deletions are lost. Restored sessions/tokens are invalidated.

Regular operation requires HTTPS and explicitly trusted proxy addresses. Keep
the HTTP backend bound to a controlled internal or loopback interface; never enable
the local HTTP exception to compensate for an incorrect proxy configuration.

## Security assessment and limitations

Review SECURITY.md and the current version report for unresolved risks.
Assess suitability for your own environment before deployment.

Run non-root with read-only root, removed capabilities, no-new-privileges, HTTPS
and controlled backend exposure. Keep only required persistent directories writable.
Do not execute untrusted files/tools or restore untrusted databases. Internal network
restrictions are additional deployment-specific protection, not an image guarantee.
Keep the host/container runtime and image patched; reassess relevant fixes, active
exploitation, unknown findings and changed deployment conditions immediately.

## Upgrade from 0.0.7

0.0.8 migrates schema 6 to 7 transactionally after a verified coherent snapshot.
Existing users, sessions, Reader token IDs/verifiers/grants and domain content are
preserved. Existing Artifacts initialize with REST management disabled; no token
is automatically upgraded to Editor. Normal migration is not restore.

Retain the previous immutable image and a complete verified compatible pre-upgrade
snapshot. Do not start 0.0.7 against schema 7: no downgrade exists. Recovery to old
software requires stopped access and an explicitly chosen full schema-6 restore;
later changes are lost. Restore invalidates sessions/tokens, so sign in again and
consciously issue required replacement credentials. Publication does not deploy
or migrate an existing installation automatically.

## Content recovery

The trusted offline CLI operation `integrity backup restore-content SOURCE
--replace` restores the complete content snapshot while retaining current users,
passwords, roles, tokens (all current expiry/status data) and login limits. Web
sessions are invalidated. Same-instance complete schema-13 source and valid current
security are mandatory. Source-only credentials never become usable; current
credentials missing from the source remain. Existing Artifact management and delivery
settings stay current. Artifacts found only in the backup start private with the original creator as owner.
Delivery, contributions and external management start disabled. Current token
limits and transfer history stay in place. Inspect `backup restore-content SOURCE --preview`
offline. Resolve conflicts before replacement. Full
`backup restore` is unchanged and still revokes restored tokens. Use the documented offline procedure and trusted sources; current security must
remain valid. Review SECURITY.md before deployment.
