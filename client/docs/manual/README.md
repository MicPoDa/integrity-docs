# Delivery, local packages and remote management

[Guide](../../HOWTO.md)

## Manual acceptance

Use an isolated account and a disposable HTTPS fixture. Replace the example
origin and identifiers below with the fixture values. Trust its CA in that
test environment only. The origin may include a deployment prefix before
`/rest/v1`. Omit the REST suffix. Verify the destination shown by login.
Enter a synthetic Reader token only at the hidden terminal prompt. Never put
credentials into arguments, agent prompts, environment variables or scripts.

```sh
integrity-client configure https://fixtures.example.org
integrity-client config
integrity-client --anonymous whoami
integrity-client login
integrity-client doctor
integrity-client --json --non-interactive whoami
integrity-client search --type skill --q fixture --limit 10 --offset 0
integrity-client versions fixture-skill --all
integrity-client show fixture-skill --recommended
integrity-client manifest fixture-skill --label one
integrity-client download fixture-skill --recommended --dry-run
integrity-client --json download fixture-skill --label one
```

Check anonymous identity first, then effective Reader access and catalog
availability. Expect no files from dry-run. It checks selection and manifest
and can log activity. Inspect the returned path for source.json, the original
manifest.json and every file below files/. Compare fixture bytes and hashes.
Repeat for a generic file artifact. Nothing is installed as a skill or executed.

Use global options before commands. Reader is the default. Missing credentials
stop the request. Explicit `--anonymous` skips the provider. Login replaces the
credential for this origin only after effective Reader verification. Login
requires a terminal and refuses `--non-interactive`. Store only dedicated
Reader tokens. Access checks cannot reveal a temporarily reduced grant ceiling.

Both lists take `--limit` (1–100, default 50), `--offset` (0–1000000, default 0)
and `--all` for repeated pages. Concurrent catalog changes may shift offsets.
Search accepts up to 200 characters and type skill or file. Select exactly one
of `--recommended` and `--label LABEL` for show, manifest and download.
Archived access needs an explicit label and Reader. Review deprecated versions.
Missing recommendations and hidden objects produce unavailable. A 404 alone
cannot establish withdrawal. No fallback or automatic activation occurs.

## Local credential cleanup

Run `integrity-client logout` while the intended server is configured.
It returns removed=true on deletion and removed=false when already absent.
This local operation leaves server tokens, settings, snapshots and other origins
intact. It refuses unsafe or mismatched records. It cannot recall credentials
already loaded by another process. Use server administration for revocation.
The API equivalent is Client.logout() for the file provider.

## Automation

Use `--json capabilities` for commands and error names. Help is plain text.
JSON schema 1 produces a single stdout object. Diagnostics use stderr.
Success carries `{"schema":1,"ok":true,"data":{}}` with operation data
(an array for lists). Failure carries e.g.
`{"schema":1,"ok":false,"error":{"code":"unavailable","message":"Check the key, label, recommendation and delivery access. Withdrawal is unconfirmed."}}`.

| Exit | Meaning |
| --- | --- |
| 0 | Success |
| 2 | Usage, settings or interaction needed |
| 3 | Credential or authorization failure |
| 4 | Unavailable or hidden |
| 5 | Network, HTTPS, redirect or service failure |
| 6 | Contract, limit, verification or consistency failure |
| 7 | Local storage or protection failure |
| 130 | Interrupted |

Use error.message for human guidance. Check the machine code before deciding whether to repeat a command.
Each successful download creates a separate snapshot. Protect stdout when
it contains private metadata. Use the separate remote group for Editor work.

## Python API

```python
from integrity_client import Client, ClientError, Config, Paths

paths = Paths.discover()
client = Client(Config.load(paths), paths=paths)
try:
    matches = client.search("fixture", kind="skill", all_pages=True)
    plan = client.download("fixture-skill", label="one", dry_run=True)
except ClientError as error:
    print(error.code)
```

Client accepts keyword arguments paths, provider, anonymous and ca_file.
Provide a trusted CA file for private test PKI. A replacement CredentialProvider
implements `reader(origin: str) -> str` with its own strict origin binding.
The default FileCredentials uses private files. Client.store_reader accepts
a secret in memory only for this provider. Config.save takes Paths.
Client.whoami, show, manifest and download return dictionaries. Search and
versions return lists of dictionaries. Use Python keywords limit, offset,
all_pages, label, recommended and dry_run. Client.doctor combines identity and a catalog check under one deadline.
No API operation prompts or exits the process.

## Local package operations

Use a disposable home and synthetic Reader account for acceptance. Keep the
same configured server for all steps. Start with a verified download. Supply
its absolute output directory to install. Use the returned snapshot ID for
later commands. Values below are placeholders. Keep JSON results private.

```bash
integrity-client download fixture-skill --recommended
integrity-client install "$download_path" --dry-run
integrity-client install "$download_path"
integrity-client inventory
integrity-client verify "$snapshot_a"
integrity-client activate "$snapshot_a"
integrity-client session-open fixture-skill
integrity-client session-status "$session_a"
integrity-client updates fixture-skill
```

Updates reports new visible labels, changed manifest references, recommendation
ID and change flag. It compares with the last scan or the installed references
on first scan. No numeric ranking is implied. Unseen older versions can appear.
Only scans explicitly invoked by the user can trigger optional downloads.
An update result does not install or activate anything.

For a new version, download and install it, then use its snapshot ID. An
existing session keeps its original copy until explicitly closed. Session
IDs and active bindings are listed in inventory. Default integration codex
requires a skill with SKILL.md. Use `--integration local` for generic files
on activate, deactivate, rollback and session-open.

```bash
integrity-client activate "$snapshot_b"
integrity-client session-open fixture-skill
integrity-client session-status "$session_a"
integrity-client rollback "$snapshot_a"
integrity-client session-close "$session_b"
integrity-client remove "$snapshot_b" --dry-run
integrity-client remove "$snapshot_b"
integrity-client deactivate fixture-skill
integrity-client session-close "$session_a"
integrity-client recover --dry-run
```

Close only after the actual consumer has exited. The client cannot discover
arbitrary external processes. Explicit removal refuses active or referenced
snapshots. Verify checks local bytes only. For an existing selection, use
`session-open KEY --offline` only within the configured freshness interval.
Online operations never fall back automatically.

### Controlled Codex sessions

Use only in an authorized environment. Check the reviewed wheel and local
Codex executable first. Setup installs one native skill, integrity-access,
from the wheel. Setup needs no server. Keep the same XDG data root across
upgrades. Repeat setup after reviewing a new wheel to update the bootstrap.

```bash
integrity-client codex setup --dry-run
integrity-client codex setup
integrity-client --json codex status
integrity-client --json codex run --dry-run
integrity-client codex run --keep
```

#### Normal Mode

For occasional use start `codex` as usual. The client is optional.
Request integrity-access for an approved task. Check `--json capabilities`,
then `integrity-client --json codex context`. With a configured client
and no inherited handle this reports normal mode without opening a session.
A known managed launch with a filtered environment needs the explicit
operator handle instead. A broken or stale hint is an error.

Resolve the desired skill with search and show. Compare origin, artifact
and version IDs and current manifest with inventory. Reuse an existing
matching installation. Only download missing content, install or activate
with explicit authority. Verify the returned snapshot matches the plan.

```bash
integrity-client --json session-open fixture-skill --snapshot "$approved" --dry-run
integrity-client --json session-open fixture-skill --snapshot "$approved"
integrity-client --json session-status "$standalone"
integrity-client session-close "$standalone"
```

Set standalone to the returned session field. Before reading, compare
snapshot, key, version and manifest and restrict reads to listed files under
path. Keep the same ID across delayed reads. Close after the last consumer
finishes. No chat association, automatic update scan, exit cleanup or
automatic instruction injection. If you lose the reference, review inventory
with the owner. Never guess or silently reopen another version.

#### Managed Mode

For projects with several active skills or parallel work, run `integrity-client codex run` from the project directory.
Request integrity-access for central skill discovery. The foreground launch
prints the handle and update results on stderr. Save the handle when using
--keep. The default releases references on successful exit. Review the
returned child returncode and retained flag. Pass only --model (-m),
--profile (-p), --no-alt-screen, --help or --version after a standalone
`--`. The real launch requires human mode. JSON and non-interactive callers
can plan it. The launcher supplies --no-daemon for a foreground lifetime.

Updates check the current Reader origin on entry. Opt-in downloads never
change activation. Use --offline explicitly for eligible existing bindings.
No automatic fallback. Within the session ask the agent to inspect the exact
verified copy. Session skills are read directly, outside native discovery.

```bash
integrity-client --json codex inspect
integrity-client --json codex attach fixture-skill --snapshot "$approved" --dry-run
integrity-client --json codex attach fixture-skill --snapshot "$approved"
integrity-client --json codex inspect
```

Inspect and attach default to INTEGRITY_CODEX_SESSION. If host filtering
removes it, supply --session with the operator's exact handle. Never infer
it from ordering. Attach requires a new key and its explicitly activated
snapshot with online validation. Read only the returned path and listed
files after inspection. Respect the sandbox if it prevents access. Do not
execute scripts. An already bound key cannot be replaced.

```bash
integrity-client codex run --reuse-bindings "$handle"
integrity-client codex close "$handle" --dry-run
integrity-client codex close "$handle"
integrity-client codex remove --dry-run
integrity-client codex remove
```

Binding reuse opens a **fresh conversation** with retained copies in the original
project and profile paths. Never use native resume or switch conversations
inside this workflow. There is no transcript mapping. Standalone session-open
provides a separate tree for isolated consumers only. Never redirect a real
profile to that tree. See [operations](../ops/README.md) before recovery.

### Optional Python adapter

Import bootstrap and Codex from integrity_client. Use bootstrap() for local
status or pass "setup" or "remove" with optional dry_run=True. Construct
Codex(client) with a configured Reader Client. Methods return dictionaries.

- context(session=None) detects standalone use or checks an explicit running
  group. The CLI supplies the environment hint. PackageManager.session_open
  accepts snapshot as an optional active-selection guard.
- status() lists groups and lock state. inspect(session) verifies snapshot
  IDs, versions, manifest references, paths and relative file lists.
- run(keep=True, args=["--version"]) invokes the executable. Optional
  reuse_bindings, offline, dry_run and on_start(plan) support controlled entry.
  Keep process supervision on the main thread.
- attach(session, key, snapshot), recover(session) and close(session)
  accept dry_run. The latter two support confirmed_stopped after review.

### Confirmed withdrawal

Only an authorized operator who independently confirmed the exact withdrawal
may use this permanent local block. Match origin, artifact and stable version
ID in inventory against the trusted evidence. A failed Reader lookup alone
is insufficient. There is no unblock command.

```bash
integrity-client confirm-withdrawal "$snapshot_a" --version-id "$version_id" --dry-run
integrity-client confirm-withdrawal "$snapshot_a" --version-id "$version_id"
```

Inspect warn_sessions and stop using the affected content. The client clears
matching selections and moves managed copies out of discovery. Close affected
references after the consumers exit. No replacement is selected.

### Python and automation

Construct `PackageManager(client)` from integrity_client. Methods return
dictionaries. Use inventory(), install(path), verify(snapshot_id), updates(key),
activate(snapshot_id), deactivate(key), rollback(snapshot_id), remove(snapshot_id),
session_open(key), session_status(session), session_close(session),
confirm_withdrawal(snapshot_id, version_id=...) and recover(). Use keyword
integration, offline and dry_run as for the CLI. All changing package commands
accept `--dry-run`. Plans skip publication, registration and binding changes.
Security denials can invalidate offline eligibility even on a failed check.
Activity logging remains enabled. Inspect recover results for damaged entries.

CLI schema 1 adds exit 4 codes not_installed, inactive, withdrawn, ineligible
and stale. Registry and in_use use exit 7. A stale selection needs online
revalidation. A withdrawal forbids further regular use. Never retry by
silently switching versions.

## Remote Editor

Use a disposable authorized test origin. Global flags precede the command.
Only the remote group selects Editor credentials. The ordinary login and
logout manage the Reader slot. Neither logout revokes anything remotely.

```sh
integrity-client remote login
integrity-client remote whoami
integrity-client remote limits
integrity-client --json remote artifacts --q example --type skill --limit 10 --offset 0
integrity-client remote import ./sample --key example-skill --version one \
  --title Example --type skill --include SKILL.md --include assets/guide.txt \
  --create-artifact --dry-run
```

Login requires hidden terminal entry and verifies effective Reader plus Editor.
Other operations accept --non-interactive. Review the plan before repeating
with --confirm and the reviewed confirmation in place of --dry-run. Select each regular file once with --include. There is no
directory expansion. Use --type file for a generic artifact. For a skill,
include nonempty UTF-8 SKILL.md. The title is the initial descriptive field.
Use metadata for further fields. No file executes. Hidden paths, link traversal,
hard links, common private filenames and recognized secret patterns are refused.
Use canonical NFC relative paths within 16 components, 128 UTF-8 bytes per
component and 512 bytes overall. Client download ceilings and server limits
both apply. Review hashes even after a successful plan. Execution plans again,
checks file identity and bytes again, then compares inventory and server integrity.

Use --create-artifact only for a new key. This is create-only. Omit it
for an existing parent and for resume. A 404 can mean hidden. Stop and
resolve identity and access separately. Inspect the private import journal
and compare the origin, key, type, IDs, title, policy, siblings and hashes.
Use --draft-id and the same title and complete selection with --dry-run to
reconcile a partial draft. Confirm only a matching byte-identical subset.
If only the parent exists, review a new draft plan under that exact parent.
An observed ID after a lost response needs independent review. No automatic
overwrite, replay, policy adjustment, deletion or publication.

### Migrating Editor automation from 0.1.0

Client 0.1.1 can run with Server 0.1.2 before a coordinated server
upgrade. Keep the Version policy workflow there. Check anonymous OpenAPI
access and update Editor jobs before switching clients. Reader commands
and local package workflows need no new confirmation.

| Action | Required change |
| --- | --- |
| create-artifact, create-version, copy-version, import (including resume) | Add a reviewed dry run and explicit confirmation on the revision-aware server |
| publish, lifecycle, recommend, clear-recommendation, distribution | Keep confirmation and regenerate plans with the new client |
| replace-policy | Only with Artifact policy. Review sibling exposure and future scope in addition to the expected ID and policy |

1. Use `--json --non-interactive remote ACTION` with the intended inputs and
   `--dry-run`. Require exit 0, schema 1 and ok true. Protect the entire
   plan from disclosure and modification. Keep stderr separate from JSON.
2. Review the origin, Editor identity, action, policy model, target IDs,
   effective visibility and channels, requested scope and selected inventory
   where applicable. Require approval of that exact plan. Never pipe a
   freshly generated fingerprint straight into a write.
3. Repeat with the same inputs and replace `--dry-run` with `--confirm`
   followed by the approved `data.confirmation`. For the SDK, replace
   `dry_run=True` with `confirm=plan["confirmation"]`. Non-interactive
   mode preserves these checks. A fingerprint has no expiry or independent
   approval authority. Discard plans when the client or server changes.
4. Stop on failure. For `confirmation_required` (exit 2) or `conflict`
   (exit 6), inspect current state before a new review. A conflict can
   follow a committed write. For `unknown_outcome` (exit 5), reconcile
   IDs and hashes first. Check `error.details.import_progress` when present.
   Never auto-retry, downgrade policy or reissue a failed create as an update.

### Select and review delivery policy

Client 0.2.0 uses anonymous HTTPS GET of /openapi.json before
management writes. Check the Server 0.4.0 management contract with required
Artifact and Version revision headers. Older servers remain eligible for
Reader delivery. They cannot accept writes from this Client. The release
number alone does not select an interface.

New parents are private with Web, REST and MCP delivery selected.
The owner controls collaboration and can change distribution across all
Versions. Verify the scope and every sibling before sharing. Only the owner
can delete a Version in the Web workspace. Draft File removal is separate.
The Client binds edits to the state observed during review. If a revision
has changed, compare the current state and reconcile local edits first.
Discard any stale confirmation. Do not retry an uncertain outcome blindly.

Read the parent with `integrity-client --json remote policy --key example-skill`.
For a reviewed change use the returned artifact_id as expected_artifact_id,
both old fields under expected, and the complete desired tuple at top level.
The following synthetic body restricts a newly created parent to Web and REST.

```json
{
  "expected_artifact_id": "replace-with-reviewed-id",
  "expected": {"visibility": "protected", "channels": ["web", "rest", "mcp"]},
  "confirm_all_versions": true,
  "visibility": "protected",
  "channels": ["web", "rest"]
}
```

Run `integrity-client --json remote replace-policy --key example-skill --body policy.json --dry-run`.
Review every listed Version and the impact on future Versions. An empty
channels list disables every delivery channel. The server compares ID and
old policy atomically. Re-read after conflict. Never reuse a stale plan.

### Operation arguments

Run remote ACTION --help for exact options. Use --key and --version for
existing versions. Use --body with a private JSON file for the following
server input objects. Never put credentials into these files.

| Action | JSON fields |
| --- | --- |
| create-artifact | key, type (skill or file), optional initial_version and create_skill_file |
| create-version | label, title, optional description, tags, metadata |
| copy-version | source_id, label, file_ids, expected_source (complete copy-source object), optional copy_fields and title |
| metadata | title, expected_updated_at and all description, tags and metadata to retain |
| rename | path (new), expected_file_id, expected_sha256 |
| publish | expected_manifest_sha256 and optional reason |
| lifecycle | status, applicable reason and expected_manifest_sha256 for activation |
| distribution | visibility and channels |
| replace-policy | expected_artifact_id, expected, confirm_all_versions, visibility and channels |

Review the complete copy source and selected IDs. With Artifact policy include both
visibility and channels in copy_fields or omit the array to copy all fields.
Partial policy resets are refused. Copy creates a draft and leaves the
source status unchanged. Use --source-id with copy-source, --revision with revision,
--path for a file and --input for add or replace. Both replace and remove-file
require --expected-file-id and --expected-sha256. Content writes verified draft
bytes exclusively to a new --output filename in the current directory.

For add, replace, rename, remove-file and metadata, save the output of
`integrity-client --json remote version --key example-skill --version one`
in a private file and review it. Supply that file with `--reviewed review.json`
or pass the Version object as `reviewed` to the SDK. Both IDs and revisions must
still match. After a conflict read again and reconcile before retrying.

```sh
integrity-client remote version --key example-skill --version one
integrity-client remote integrity --key example-skill --version one
integrity-client --json remote publish --key example-skill --version one \
  --body publication.json --dry-run
integrity-client remote logout
```

For create-artifact, create-version, copy-version, import, replace-policy,
publish, lifecycle (including withdrawal), recommend,
clear-recommendation and distribution, inspect the plan, then replace
--dry-run with --confirm followed by its exact confirmation fingerprint.
Every request rechecks server access. Review the parent recommendation too.
Local activation, verification and removal have no such server effects.

### Python Editor API

```python
from integrity_client import Config, Paths, Remote

remote = Remote(Config.load(Paths.discover()))
remote.whoami()
versions = remote.run("versions", key="example-skill", limit=10)
plan = remote.import_directory(
    "./sample",
    key="example-skill",
    version="one",
    title="Example",
    include=["SKILL.md", "assets/guide.txt"],
    kind="skill",
    dry_run=True,
)
```

Remote accepts paths, provider and ca_file as keyword arguments. An EditorProvider
implements editor(origin), store_editor(origin, token) and remove_editor(origin).
Use Remote.store_editor with securely obtained input for verified storage.
Remote.logout removes only that slot. Remote.run uses the CLI action name and
underscore keywords, including version, source_id and expected_sha256. Pass
data as a dictionary and content as bytes. Content returns bytes. Other results
are dictionaries or lists. Use dry_run=True and confirm=plan["confirmation"]
in separate calls for governed operations. Pass create_artifact or draft_id to
import_directory when intended.

Schema 1 adds confirmation_required (exit 2), editor_required (3) and
unknown_outcome (5). ClientError.details when present maps to error.details,
including import_progress for interrupted changes. A successful read-back
can report postcondition_verified with observed state. This confirms the
resulting state only. Never blindly repeat a failed or ambiguous write.

## Codex execution permissions

Bootstrap 1.1.1 distinguishes sandbox access from server authorization.
Use [one-time approvals](../ops/README.md#sandbox-approvals) for blocked
Reader queries. A network failure alone does not establish a sandbox
restriction. Doctor reports possible causes without exposing underlying
exception details. The CLI itself never requests host privileges.
