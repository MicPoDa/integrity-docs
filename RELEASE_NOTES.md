# Integrity Server release notes

## Integrity Server 0.5.0

Published 2026-12-26 UTC. [Release index](server/releases.json)
· [Security review](security/server/0.5.0.md)
· [Components](server/components/0.5.0.json)

Server 0.5.0 moves from schema 11 to 13. Keep the matching 0.4.0 image,
configuration and verified schema 11 backup together for rollback. Review
ownership transfer history, separate REST and MCP controls and the new
grant-specific expiry limits. Client 0.2.0 remains the management client.

Open Help for offline guides. Token owners can opt finite credentials into
automatic renewal. No existing credential is enrolled. Operators must
schedule one local daily job and can preview it with
`integrity token renew-due --dry-run`. Set deadlines to limit repeated
extensions. Filter Access Tokens by renewal and review durations in the list.
System Admins can transfer a filtered selection of Artifacts atomically.

## Integrity Server 0.4.0

Published 2026-12-26 UTC. [Release index](server/releases.json)
· [Security review](security/server/0.4.0.md)
· [Compatibility](COMPATIBILITY.md)

`ghcr.io/micpoda/integrity@sha256:9aa84a79a0961894be54aa85a3a2d9c78534161cd2887c7909f6034cebfaace9`

**Breaking management change.** Use Client 0.2.0 for REST writes.
Review IDs and revisions before editing. On conflict read again and
reconcile local work. Only an owner with Editor rights can delete a
Version through the Web workspace. Withdrawal keeps the source available
for authorized copying. New Artifacts are private. Owners can transfer
ownership or allow contributions. Filter the list by access and visibility.

**Before upgrading**, suspend writers and isolate traffic. Keep a verified
schema 10 backup, independent recovery copy and matching previous image.
Migration to schema 11 preserves existing collaboration. Set
`INTEGRITY_MIGRATION_OWNER` to an active Editor if a creator is unavailable.
Review assignments, contributions and access before restoring service.
Roll back using the prior backup and matching image together.

MCP draft, publication, lifecycle and recommendation tools start disabled.
Enable only for trusted editors and selected Artifacts. Reader tokens
cannot write. Review the [remaining risks](security/server/0.4.0.json),
including four unresolved native advisories, before deployment.

## Integrity Server 0.3.0

Published 2026-12-25 UTC. [Release index](server/releases.json).

`ghcr.io/micpoda/integrity@sha256:8a03b600a4387733951097c58825732658e0c95b719964048edaf5972c02def5`

Filter active versions before choosing the newest 20, 200 or all matches.
Recommendation actions appear above lifecycle changes. Select an eligible
status in My Profile to enable or disable a token immediately.

System administrators can switch between Health and Settings. An orange
Maintenance badge identifies a manual pause as the only readiness blocker.
Standalone notices work without the workspace or database. The public
overview describes the optional read-only MCP library.

Ten Python runtime packages and the Python 3.14.11 base image were refreshed.
The upgrade from 0.2.4 keeps schema 10, REST v1 and Manifest 1. Client 0.1.2
passed isolated HTTPS checks. Isolate traffic, retain the previous image
and verify an independent backup before upgrading. Check readiness and
effective access before reopening.

## Integrity Server 0.2.4

Published 2026-12-19 UTC. [Release index](server/releases.json).

`ghcr.io/micpoda/integrity@sha256:158013e9b31f55f9f746648fc36f0daec684d3bad40f6bb6d392ec171c4bfc24`

Upgrade directly from 0.2.2. The 0.2.3 development work is included.
The separate system administrator role controls global REST, REST
management, MCP and manual maintenance. Use the console to grant the role.
Check local paths and effective controls with `integrity status --details`.
Treat its output as private. MCP requires separate deployment enablement.

Editors can start a Skill from a template, review portable export names
and long-file warnings, and retain manual import choices. Deletion requires
the exact version label. Deleted labels remain reserved and visible to Editors.

Isolate traffic and verify an independent schema-9 backup before migration.
Keep the old image and configuration. Verify schema 10, account grants,
effective interfaces and a fresh backup before resuming normal operation.
Rollback requires the matching earlier backup. Never run the older Server
against schema 10. Client 0.1.2 continues to use REST v1.

See the [security review](security/server/0.2.4.md) and
[component register](server/components/0.2.4.json).

## Integrity Server 0.2.2

Published 2026-12-19 UTC. [Release index](server/releases.json).

`ghcr.io/micpoda/integrity@sha256:9f0786af0a6530ad9e334366050e3eb05dfc136b3ede1a68295e59b6574c47af`

This release includes the 0.2.1 development work. Editors can export
individual portable Skill ZIPs, review multiple imports for duplicates and
whitespace changes and create selected drafts together. New Skills created
through ZIP import start protected with distribution disabled.

Search reacts to filters and typing. Artifact filters include distribution
channels. Version actions, Files and History navigation, profile preferences
and token navigation have changed. The content restore preview counts
Versions present only in the current database.

Install [Client 0.1.2](client/releases/0.1.2/RELEASE_NOTES.md) before upgrading
for REST Editor writes. REST v1 and Manifest 1 remain unchanged. Review
[compatibility](COMPATIBILITY.md) and [operating risks](security/server/0.2.2.md).

Stop traffic and writes and verify a matching independent schema-8 backup
before upgrading from 0.2.0. Keep MCP off throughout the upgrade. Startup
adds optional time zone preferences in schema 9. Verify identity, sign-in,
readiness, authorization and backups before resuming. Rollback requires
the previous image and matching backup. No in-place downgrade.

## Integrity Server 0.2.0

Published 2026-12-16 UTC. [Release index](server/releases.json).

`ghcr.io/micpoda/integrity@sha256:e53123daa2f1198103c23ee35aa129c16c9f5355cfd032e550e11653da916883`

Schema 8, REST API v1 and Manifest schema 1.
One package and image include MCP SDK 2.3.0. Read-only Streamable HTTP
at /mcp is off by default. When separately enabled it requires a Bearer
grant with effective Reader access even for public Skills. Search, select
and read follow Artifact policy and lifecycle. No write tool. Never treat
verified text or references as trusted instructions.

Visibility and Web, REST and MCP channels now apply to every Version of
an Artifact. Existing management flags survive. Check all siblings before
an Editor replaces policy. An incompatible legacy assertion returns
409 artifact_policy_required. Separate audiences need separate Artifacts.
Content restore checks lifecycle conflicts and retains current policy by
stable identity. Full restore reinstates historical settings and invalidates
sessions and tokens.

| Server | Client | Operating boundary |
| --- | --- | --- |
| 0.1.2 / 7 | 0.1.0 | Previous pairing, Version policies |
| 0.1.2 / 7 | 0.1.1 | Verified on the pinned 0.1.2 image |
| 0.2.0 / 8 | 0.1.0 | Partial. Directory import requires protected Web-only policy and can leave an empty draft. Inspect parent, management and draft before retry |
| 0.2.0 / 8 | 0.1.1 | See the [compatibility matrix](COMPATIBILITY.md) for verified scope |

Schedule downtime. Verify an independent schema-7 backup and matching old
image first. The automatic migration intersects all non-deleted Version
policies including drafts. Missing rows contribute protected Web-only.
Public requires unanimous public. Empty parents become protected with all
channels off. New application-created parents start protected with all
three channels selected. Inspect restrictions before resuming access.
Roll back offline using the previous image and its verified snapshot on
separate storage. Never downgrade a live database. Reconcile security and
any lost writes before reopening.

Review [security](SECURITY.md) and [source materials](THIRD-PARTY-NOTICES.md). Keep MCP disabled through adoption.

The existing pydantic-core binary also contains version indicators for
serde_json 1.0.151 and url 2.5.8. Review RUSTSEC-2026-0649, -0650, -0659
and -0592 for both server versions. Direct source review found no affected
call path. Binary reachability remains unresolved. Review both dynamic
and static libffi vendor advisories. The builder now avoids generating
application bytecode during resource verification. Clean image builds
still have installer metadata and package-manager log differences.

The reviewed builds differ only in installer metadata and package-manager
timestamps at the regular-file level. This is informational. Verify actual
published digests without exceptions. Three libffi advisories remain
bounded by the service interface. The fourth requires absent vector
support. See the version-specific security report before use.

## Integrity 0.1.2

Application **0.1.2**, database schema **7**. Previous published version: **0.0.8**.
Includes the intermediate local 0.1.0 and 0.1.1 development stages.
Publication does not update existing installations.

### Independent backup storage

Configure INTEGRITY_BACKUP_DIR independently of data and log directories, including
separate Docker mounts. The compatible default remains DATA_DIR/backups; explicit
CLI backup destinations continue to work. Initialization, migration and pre-restore
safety copies honor the configured directory and capacity/access requirements.
No existing backup is automatically moved or deleted. Failed required preservation
stops the dependent operation.

### Clearer catalogue and account controls

REST Management has a dedicated accessible icon/status column and an All/Enabled/
Disabled Web filter combined with search, existing filters and pagination.
Version count and combined Active/Deprecated/Draft badges replace the misleading
single newest-Version status. Historical-only results prefer Withdrawn over
Archived; Deleted is excluded. Desktop abbreviations have tooltips and a legend;
mobile cards spell states out. Titles/descriptions are bounded; description
previews normalize controls/whitespace and retain at most 240 characters/two lines.
Stored content and regular REST contracts are unchanged.

Owner-only Web Change expiry edits only the expires_at field of a still-valid
Token, from server now+1h through now+90d. Both extension and shortening are allowed;
unbounded credentials can become finite. Expired/revoked credentials cannot be
revived. Green play, blue pause and neutral terminal symbols distinguish states;
a warning appears within 14 days even for paused credentials. Grants, names,
secrets, verifiers and other fields remain unchanged.

Password-change fields use standard autocomplete guidance without dummy fields
or timed clearing. Application responses never prefill passwords. Firefox or an
external password manager may still override those hints; login autofill remains.

### Separate content restore

New trusted offline command: `integrity backup restore-content SOURCE --replace`.
It restores the complete content snapshot while preserving current users/passwords,
roles, all Token fields including later expiry/revocations, and login throttles.
Current-only Tokens remain; source-only Tokens are not imported. Web sessions are
invalidated. Matching Artifact identities retain current management protection;
restored-only Artifacts are management-disabled. Later content disappears and old
lifecycle/publication/visibility can return, so review the intended rollback.

Only trusted complete schema-7 snapshots of the same instance and a fully valid
current database with users are supported. Missing historical current-user
references/identity conflicts fail. A verified current safety copy, exclusive
lease, staged validation and atomic DB replacement protect the operation;
publication interruption retains maintenance and requires controlled recovery.
Instance bytes/mtime and current manual maintenance remain. This is not corrupt-
current-database repair, cross-instance import or content merging.

Existing full `backup restore` is unchanged: restored Sessions are invalid and
restored Tokens permanently revoked. Use full recovery for supported disaster-
recovery cases and consciously reissue credentials. Do not retry failed restore
operations automatically or use hostile backups.

### Upgrade and security

Upgrading from published 0.0.8 keeps schema 7; no migration is added. Preserve a
verified compatible pre-upgrade snapshot, previous immutable image and runtime
configuration. Existing users, sessions, tokens, content and Artifact management
settings survive ordinary update/recreation. Downgrade/recovery decisions remain
explicit operator actions; publication itself performs no deployment.

The historical assessment below is superseded by the [current report](security/server/0.1.2.md).
The assessment retains **79 CVEs, 14 additional tracker entries and eight unresolved
findings**. Newly matched glibc CVE-2026-148716 concerns availability under crafted
DNS responses with RES_NOAAAA enabled (upstream CVSS 3.1 score 3.1). Do not enable
no-aaaa; use controlled trusted DNS and reassess on changed resolver use. No matching
supported fixed version, CISA KEV entry or OSV match was reported in the dated checks.
This is not a vulnerability-free claim. Review SECURITY.md and required non-root,
read-only-root, capability removal, no-new-privileges, HTTPS and exposure safeguards.

No new runtime dependencies, roles or external authentication methods. Regular
REST delivery/management boundaries remain. MCP, OAuth, automatic Skill execution
and installation are not implemented. Full release validation is required for the
exact published image; private network assumptions do not protect arbitrary users.

### Published immutable image

Image: `ghcr.io/micpoda/integrity:0.1.2` (linux/amd64).

Registry manifest: `sha256:fd2e38c4e3a9e340fc9d2a0cded09c6fcf0c70afed75dd604c23f76b9a47fdf8`.

Image/config digest: `sha256:42260b10cc417cb79e7292cd7f9fb298f104b9a6238d16623fd4f182bc242308`.

Pinned reference: `ghcr.io/micpoda/integrity@sha256:fd2e38c4e3a9e340fc9d2a0cded09c6fcf0c70afed75dd604c23f76b9a47fdf8`.

The same image passed release validation before publication. Publication does not itself establish productive adoption.
