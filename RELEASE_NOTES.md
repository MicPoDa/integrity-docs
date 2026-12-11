# Integrity 0.0.7 — Release notes

Approved for publication on 2026-12-11. The verified published predecessor is
0.0.3. Intermediate development versions are included in this consolidated change
summary and are not assumed to have been public releases. Actual immutable image
identities and publication checks are recorded separately after publication.

## Included capabilities

- Local user accounts, secure password/session login, independent Reader, Editor
  and User Administration grants, account/password recovery and CSRF protection.
- Artifact/Skill catalog, exact Version identities/labels and a responsive workspace
  with breadcrumbs, dedicated detail views, file preview and integrated UTF-8 editor.
- Multipart files as SQLite BLOBs, per-file exact-byte SHA-256, stored JSON Manifest
  snapshots with independent fingerprints/revisions and explicit full integrity checks.
- Draft publication with immutable published files/paths/labels, the approved
  lifecycle transitions, explicit active-only recommendation and no version fallback.
- Terminal logical deletion with internal identity/label reservation in the current
  dataset; exact historical access for authorized archived Versions and no regular
  delivery of withdrawn/deleted content.
- Selective creation of an independent draft from a non-deleted Version of the same
  Artifact, including withdrawn under Editor administration. Selected bytes are
  verified; metadata/visibility/channels are optional, with atomic conflict handling.
- Independently revocable Reader Access Tokens, own/admin management and read-only
  external REST search, exact/recommended resolution, unchanged Manifest and verified
  File download with public/protected visibility and per-Version channel controls.
- Token-only REST whoami, separate Web-user session lookup, seven OpenAPI areas and
  a complete HTTP/authentication/permission/CSRF inventory with safe client examples.
- Persistent maintenance, daily structured logs, administrative CLI and coherent
  verified backup/exclusive full restore with session/token invalidation.

## Data compatibility and upgrade

Application version is 0.0.7; SQLite schema version is 6. Version 0.0.3 had only the
JSON instance record. Startup introduces the database while retaining that record's
identity/bytes/timestamps. Supported existing schemas migrate through the numbered
validated transactional forward steps, with a consistent pre-migration snapshot.
Normal migration preserves users, credentials and domain data; it does not apply
restore-only revocation. No automatic downgrade, repair or empty database replacement.

Stop the old application, retain its image/configuration and make a compatible
verified backup before upgrade. Keep the same persistent data and independent log
mounts. Older software cannot safely operate schema 6. Rollback requires compatible
old software and a deliberately selected compatible data state; do not delete volumes.

A complete restore replaces the dataset with the snapshot; subsequent additions,
changes, deletions and reservations are lost. Restored Web sessions are invalidated
and all restored Access Tokens revoked before readiness. Issue new client tokens.
There is no partial/reparative restore or independent revocation/tombstone database.

## Operating and security requirements

Use supported Linux/amd64 Docker with writable persistent mounts for the configured
non-root user, read-only root filesystem and controlled backend reachability.
Regular authentication requires HTTPS, normally through an explicitly trusted
TLS-terminating reverse proxy. The local HTTP exception is only for deliberately
isolated tests. Secure/HttpOnly/host-only/SameSite cookies, exact Origin/CSRF checks
and trusted proxy configuration remain required. Do not expose the backend freely.

Never place credentials in URLs, logs or process arguments. Token secrets are shown
once; client-visible token names should contain no confidential/personal information.
Web Cookies and REST Bearer are not interchangeable. An explicitly invalid Bearer
never falls back to anonymous access, even for public content.

## Limits

REST is read-only and issues Reader tokens only. MCP/OAuth, external storage,
external writes, automatic Skill installation/execution and implicit latest/highest
selection are not implemented. Markdown rendering and syntax highlighting are absent.
Non-lossless text formats remain available through raw byte upload/download.

Checksums establish agreement with stored expectations, not authorship, safety or
independent authenticity against privileged host/Docker administrators. Copies already
downloaded cannot be recalled. Logical deletion is not secure erasure of SQLite pages
or backups. The two documented upstream deprecation warnings remain visible and are
scheduled for targeted follow-up; they are distinct from vulnerability findings.

The owner accepted the documented distribution risks until 2027-01-10. The
assessment retains 78 CVEs and 14 tracker entries, including eight unresolved
findings. No material risk was demonstrated in the evaluated service paths; this
is not a vulnerability-free guarantee. SECURITY.md documents the complete inventory,
required deployment conditions and reassessment triggers. Controlled internal
networking is additional installation-specific mitigation, not a public-image
guarantee. Production upgrade remains an explicit controlled operator operation.

## Published immutable image

Image: `ghcr.io/micpoda/integrity:0.0.7` (linux/amd64).

Registry manifest: `sha256:4e2a3381db8480f61363ddee7ad66f636d9fa483ef6b0167197dd69ce68d5fe6`.

Image/config digest: `sha256:0d858dfe94ef80f3632be9d066c8105c3a199d67a3bcbcc611a84f1a8a841683`.

Pinned reference: `ghcr.io/micpoda/integrity@sha256:4e2a3381db8480f61363ddee7ad66f636d9fa483ef6b0167197dd69ce68d5fe6`.

The same image passed release validation before publication. Publication does not itself establish productive adoption.
