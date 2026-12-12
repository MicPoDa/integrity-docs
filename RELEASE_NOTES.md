# Integrity 0.1.2

Application **0.1.2**, database schema **7**. Previous published version: **0.0.8**.
Includes the intermediate local 0.1.0 and 0.1.1 development stages.
Publication does not update existing installations.

## Independent backup storage

Configure INTEGRITY_BACKUP_DIR independently of data and log directories, including
separate Docker mounts. The compatible default remains DATA_DIR/backups; explicit
CLI backup destinations continue to work. Initialization, migration and pre-restore
safety copies honor the configured directory and capacity/access requirements.
No existing backup is automatically moved or deleted. Failed required preservation
stops the dependent operation.

## Clearer catalogue and account controls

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

## Separate content restore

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

## Upgrade and security

Upgrading from published 0.0.8 keeps schema 7; no migration is added. Preserve a
verified compatible pre-upgrade snapshot, previous immutable image and runtime
configuration. Existing users, sessions, tokens, content and Artifact management
settings survive ordinary update/recreation. Downgrade/recovery decisions remain
explicit operator actions; publication itself performs no deployment.

The project owner explicitly accepts documented 0.1.2 distribution and Editor-token
risks through **2027-01-10 inclusive**, without extending the existing deadline.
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

## Published immutable image

Image: `ghcr.io/micpoda/integrity:0.1.2` (linux/amd64).

Registry manifest: `sha256:fd2e38c4e3a9e340fc9d2a0cded09c6fcf0c70afed75dd604c23f76b9a47fdf8`.

Image/config digest: `sha256:42260b10cc417cb79e7292cd7f9fb298f104b9a6238d16623fd4f182bc242308`.

Pinned reference: `ghcr.io/micpoda/integrity@sha256:fd2e38c4e3a9e340fc9d2a0cded09c6fcf0c70afed75dd604c23f76b9a47fdf8`.

The same image passed release validation before publication. Publication does not itself establish productive adoption.
