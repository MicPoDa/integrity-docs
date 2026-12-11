# Integrity 0.0.8

Application **0.0.8**, database schema **7**. Previous published version: **0.0.7**.
Publication does not automatically update an existing installation.

## External content management

Editor Access Tokens include Reader within their original grant ceiling and current
owner permissions. My Account defaults to Reader and offers Editor only to eligible
users. Whoami reports token ID/name, effective Reader/Editor and expiry without owner
identity. Credential format, hashing, lifecycle and restore invalidation are retained.

The separate mandatory-Bearer `/rest/v1/management` API supports Artifact/Draft
creation, selective Version copy, metadata and exact-byte file management, retained
Manifests/integrity, explicit publication, lifecycle, recommendation, distribution
and terminal logical deletion. Existing optimistic identity/hash/timestamp/source
preconditions prevent silent overwrites. Withdrawn Versions may be copied server-side
into a new Draft, but are not generally downloadable. Deleted content stays excluded.

Artifact-wide REST management protection is independent of per-Version distribution.
Existing/Web-created Artifacts start protected; REST-created Artifacts are manageable.
Only Web Editors can change that gate. Editor tokens cannot manage accounts, tokens
or the gate. Disabled/inaccessible objects return generic 404. Ordinary delivery
remains compatible and does not become an administrative bypass for Editor tokens.

## Workspace and branding

The shared public/protected header includes the supplied transparent Integrity logo
and bundled 16/32/48 favicons, retaining the existing wordmark and green design.
Editors may set/clear recommendation directly from active Version row menus through
the existing explicit dialogs, immediately before the destructive action. Replacement
identifies the previous recommendation; publication never changes it automatically.
Responsive design, keyboard and browser touch-input simulation have been checked.

## Upgrade and operation

Schema 6 → 7 uses the next embedded Python migration, a verified prior snapshot and
a single transactional change. One Artifact boolean and the existing token grant
constraint are extended; previous users, sessions, Reader credentials, content,
Manifests, lifecycle, recommendation and distribution are preserved. No existing
Artifact is automatically management-enabled. No new runtime dependency is added.

Retain a complete verified compatible pre-upgrade snapshot and old immutable image.
No schema downgrade exists. Recovery to old software requires stopped access and
an explicit full compatible restore; later changes are lost. Restore invalidates
sessions/tokens, whereas normal migration preserves them. Trusted-origin backups
remain required; hashes do not authenticate a malicious database.

## Security and known limitations

Editor tokens are powerful credentials: authorized clients can publish and delete
within all management-enabled Artifacts. There are no token-specific Artifact ACLs,
new approval roles or server-enforced human-approval workflows. Keep standards
management-disabled and issue/revoke credentials deliberately. HTTPS, controlled
backend exposure, non-root, read-only root, drop ALL capabilities and
no-new-privileges remain required.

Current distribution evaluation retains 78 CVEs and 14 additional tracker entries,
including eight insufficiently assessed findings. No matching available fixed
version, exact current CISA KEV entry or OSV match for the locked Python packages
was found. This is not a vulnerability-free claim. The owner explicitly accepts the documented 0.0.8 distribution and Editor-token
risks through **2027-01-10 inclusive**, without extending the existing review
deadline. The eight unknown findings remain unresolved.
Public SECURITY.md provides the complete disclosure and operating conditions.

MCP, OAuth, Skill execution/automatic installation, external storage and complex
policy/ACL systems remain unimplemented. Two existing upstream deprecation warnings
remain documented; no broad dependency update or suppression was performed.

## Published immutable image

Image: `ghcr.io/micpoda/integrity:0.0.8` (linux/amd64).

Registry manifest: `sha256:2e5a019b0a3aeb59c213bb4082746cb8814d14057d0970eff06120d6b62bef56`.

Image/config digest: `sha256:de4160c69e5c2defc1ed6b181f0e3026a164c50a6983ee4b5c5ab7cc9ec88739`.

Pinned reference: `ghcr.io/micpoda/integrity@sha256:2e5a019b0a3aeb59c213bb4082746cb8814d14057d0970eff06120d6b62bef56`.

The same image passed release validation before publication. Publication does not itself establish productive adoption.
