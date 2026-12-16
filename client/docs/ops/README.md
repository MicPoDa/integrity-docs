# Per-user storage

[Guide](../../HOWTO.md)

The Linux layout follows the [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir/latest/).
Append `integrity-client` to each base below. Use defaults for unset or empty
variables and ignore relative values. Create only required directories on demand.
No additional application directory belongs directly under the home directory.

| Base | Default | Contents |
| --- | --- | --- |
| XDG_CONFIG_HOME | `$HOME/.config` | config.json and credentials/ |
| XDG_DATA_HOME | `$HOME/.local/share` | Verified downloads, package store, registry and session copies |
| XDG_STATE_HOME | `$HOME/.local/state` | Recovery state and separate logs |
| XDG_CACHE_HOME | `$HOME/.cache` | Disposable downloads and catalog responses |
| XDG_RUNTIME_DIR | Provided by the session | Optional transient coordination only |

Use a private user-owned runtime base only when suitable. Without one, use
a safe private alternative for coordination or refuse the affected operation.
Stage atomic publication on the destination filesystem. The installer chooses
the user executable directory, commonly `$HOME/.local/bin`. No root access.
The `paths` command reports effective locations including overrides,
the executable and unused optional locations without exposing secret values.

Local activity logs use UTC. Configure directory, level, text or JSONL format
and retention (14 days by default). Restrict cleanup to owned log files.
Never log credentials, request bodies or confidential artifact content.
Cache deletion must not remove installed versions or authoritative local state.

## Settings and files

`configure` atomically replaces configuration schema 1. Supply all non-default
options each time. Use `--timeout 15` for a 15 second socket timeout (1–120).
Use `--deadline 120` for the overall network budget in seconds (1–3600).
Existing schema 1 settings without deadline default to 120 seconds. One
monotonic budget covers DNS, connection, TLS, headers, body, all pages or
files, and the final version check. Each doctor call shares its budget across
identity and catalog. Timeout returns code timeout, exit 5. Terminal input,
credential provider latency and blocking local filesystem operations have
no hard deadline. A blocked system call in a network worker may outlive
the caller. Late workers cannot publish local downloads. Remote writes may still commit.
At most 32 network workers can be outstanding per process.
No automatic retries, redirects, proxy discovery or credential fallback.
Trust the platform TLS roots and protect the process environment.

Set `--level info` (all client operations), error (only failures) or off.
Set `--format jsonl` or text and `--retention 14` (1–3650 calendar days).
Use `--log-dir` only with a dedicated absolute private directory. Otherwise
logs go under state/logs. Emission is best effort. Local inventory, verify,
session-status and Codex context, inspect and status only attempt to append
to an existing daily log. Missing or read-only logs do not block inspection.
On other emissions, expired
activity-YYYY-MM-DD.log and .jsonl files are eligible for removal.
Review storage separately if durable audit records are required.

Keep XDG bases on trusted local filesystems. Use 0700 application directories
and 0600 files. Avoid links. Credential storage is plaintext. The binding
is SHA-256 of the normalized HTTPS origin including any deployment prefix.
The reader file is credentials/BINDING.reader.json under config. Use `logout` before switching to remove that local copy. Changing
servers preserves earlier credentials and snapshots separately. Check the
origin and server identity before switching back. Revoke compromised credentials
at the server. Cache and runtime coordination are unused in this build.

## Limits and failure recovery

Use `config` to inspect the effective origin, timeout, deadline and logging
settings without loading a credential. The HTTPS origin and Reader token
are each bounded to 2,048 characters. Configuration and credential records
are limited to 16 KiB each. See the [manual](../manual/README.md) for
query and paging bounds.

Each successful download produces downloads/BINDING/verified-ID under data.
A unique staging directory on that filesystem isolates concurrent downloads.
Failures clean up that attempt. After abrupt termination, ignore .partial-
directories and review them only after all invocations exit. Rename provides
atomic visibility. Power-loss durability depends on storage. Rollback requires online validation. Recheck hashes before later use. Concurrent settings or credential
replacements leave the last successful atomic replacement in effect.

Bound JSON to 4 MiB per response, combined list output to 10,000 rows and
16 MiB of serialized pages. Limit snapshots to 1,024 files, 64 MiB each and
256 MiB total. Paths admit up to 64 components, 255 UTF-8 bytes per component
and 1,024 characters overall. Control characters, unsafe components, device
names, traversal and ambiguous case or normalization collisions are rejected.
Do not bypass a limit or treat an incomplete listing as a complete catalog.

## Persistent package store and recovery

Configuration schema 1 accepts `--offline-seconds` (0–31536000, default
86400, zero disables offline starts) and `--auto-download` (off by default).
The Python equivalents are offline_seconds and auto_download. Reapply all
desired settings together. Use a trustworthy clock. Changes apply when the
next client reads the configuration.

Under data/packages/BINDING, registry.json indexes managed packages and
checkpoint.json records the last committed state and pending filesystem action.
Keep both files and all referenced trees together. Each snapshot directory
uses its stable digest and contains source.json, manifest.json and files/.
The client never edits an installation in place. Session-ID directories
have private copies. Codex paths end in skills/KEY. Closing removes only
the verified managed payload. Other consumer files and the home can remain.
Do not place unrelated data in reserved staging, blocked or removal paths.

Stop local operations before maintenance. Preserve the whole origin directory
before intervention. Check free space for downloads, installed and session
copies plus temporary metadata. Run `recover --dry-run` then `recover`.
Recovery validates the checkpoint, completes pending moves, restores the
registry projection, quarantines blocked sessions and cleans marked stages.
Verify reported snapshots before further use. Review damaged entries and
unexpected destination contents manually. Do not delete the checkpoint,
replace hashes, clear the registry or roll back withdrawal history to force
access. A damaged or missing authoritative checkpoint with existing state
requires trusted manual reconciliation. No automatic snapshot removal occurs.
After an ambiguous result, recover and inspect inventory before retrying.

Freshness uses elapsed UTC seconds since the last successful online eligibility
check for the same credential and snapshot. Known expiry, revoked access,
credential changes, clock reversal, local damage and confirmed withdrawal
block offline use. A 404 can invalidate freshness without classifying a
withdrawal. A network failure grants no new time. An explicit offline start
cannot discover an intervening remote change.

## Editor storage and interrupted changes

The separate file credentials/BINDING.editor.json uses the same private modes
and origin checks as the Reader slot. Check both via paths. Remove each with
its corresponding logout before disposing of an isolated home. Logout cannot
cancel in-flight work, remove other origins or invalidate server credentials.

The same overall deadline covers Editor authentication, planning, transfers
and reconciliation. If time runs out during a write, the server may finish
after the client returns. Preserve private plans and progress locally. Read
back exact IDs, hashes, state and recommendation with a new request. A hidden
object, especially after deletion, cannot prove success. Resolve discrepancies
with the owner before proceeding. No background retries or compensating deletes.
See the [remote guide](../manual/README.md#remote-editor).

## Codex recovery

Setup owns only ~/.agents/skills/integrity-access/SKILL.md, its dedicated
directory and a bootstrap receipt in client data keyed by destination.
It leaves configuration, instructions, neighbor skills, packages and tokens
alone. Stop consumers before updating or removing it. Inspect the dry-run
and compare current and packaged hashes. On interruption rerun setup with
the same reviewed wheel. Missing ownership, extra files, links or manual edits
require inspection. Preserve any conflicting content outside discovery
before proceeding. An interruption before the receipt can leave an empty
unowned directory. Never adopt it just because its name matches.

1. Inspect codex status for this origin. If registry recovery is necessary,
   follow the checkpoint procedure above first. Preserve untracked lock files
   for manual review. Never infer ownership or process death from age or PID.
2. A locked handle is busy. After a crash, reboot or interrupted launch,
   confirm all consumers including descendants have stopped. A host may
   close inherited descriptors. Never force release a live group.
3. For an unlocked running group, preview with
   `integrity-client codex recover HANDLE --dry-run`. After checking the
   bindings use --confirmed-stopped instead. This restores ready state only.
   Binding reuse checks eligibility again. A nonzero child exit normally retains
   a ready group. Inspect verifies local bytes only.
4. For incomplete preparing or closing groups, review
   `integrity-client codex close HANDLE --dry-run` and explicitly close
   with --confirmed-stopped to discard remaining managed copies. Never close
   a member through session-close. Retained ready groups also require explicit
   close. Do not delete changed files to force cleanup.
5. On withdrawal stop use and notify affected consumers. Existing handles,
   open files or content already loaded outside client control cannot be
   recalled. No process is killed. Investigate quarantine failures manually.

## Daily operating policy

Leave Reader configured if appropriate. For expressly requested central
changes the owner should provision Editor only for the task via the hidden
remote login prompt in a separate terminal. Review draft and governance
plans independently. Run `integrity-client remote logout` on completion,
failure or interruption and verify the missing local credential. This keeps
Reader intact and does not revoke the server token. No credential broker is
provided. Other processes under the same account may access either file.

Normal Mode uses standalone copies. Record IDs privately and close them
manually. Inventory and session-status support review after interruption.
Local checks detect tampering and operator-confirmed withdrawal. They do
not renew eligibility or poll the server. Revalidate before new use. Never
infer withdrawal from a hidden resource. Already read data and independent
applications remain beyond client control. Use Managed Mode for automatic
entry checks and foreground cleanup. Do not mix standalone IDs with launcher
handles. After changing wheels repeat bootstrap setup to apply version 1.1.1.

## Sandbox approvals

Start in the regular sandbox. Codex decides where a command may run.
Integrity verifies the Reader grant and the server's delivery rules on
each request. A network error can come from the sandbox, DNS, a connection
or HTTP transport. Inspect the JSON error code because several conditions
share exit 5. Keep HTTPS verification enabled.

| Operation | Access and response to failure |
| --- | --- |
| Local reads such as inventory, verify, session-status and codex inspect | Read and lock private data. Keep inside the sandbox. Never request elevation just for a missing activity event. |
| Reader lookups including doctor, search, show and manifest | On network failure, request one-time Codex approval for the identical, necessary standalone command. Allow one approved attempt. Stop on failure or denial. |
| Configuration and login | Owner terminal only for credentials. Configuration and the origin-bound provider write under the client XDG config root. |
| Download and package changes | HTTPS and private downloads or package storage. Inspect current state after interruption. Never repeat an uncertain change. |
| Session open, attach, close and recovery | Opening and attaching normally require network validation. Copies, registry, checkpoint and cleanup need package-root writes. Check inventory and the exact handle before any fresh, separately approved action. |
| Remote Editor | Never a fallback. No automatic replay, including after a lost response. Retain all independent confirmation and reconciliation requirements. |

A read may emit best-effort activity records and rotate logs in the configured
state directory. Failed authorization may invalidate offline eligibility.
Missing log events do not prove a command never ran. Stop on authentication,
authorization, TLS, integrity, unsafe storage or unresolved state. Keep
commands separate from shell pipelines. Request approval for the exact
executable and arguments. Never request a writable home or relax the host
policy. If the host cannot prompt, stop and involve the owner.

### Optional host rules for review only

The recommended default is no persistent exception. Where host policy
permits, [Codex approvals](https://developers.openai.com/codex/agent-approvals-security/)
can cover individual invocations. [Codex rules](https://developers.openai.com/codex/rules/)
match argument prefixes. For example, the following illustrative rules
still request confirmation. Replace the illustrative executable path with
the verified absolute path. Do not install them as part of setup. A rule cannot be assumed to override a host that disables escalation.

```text
prefix_rule(pattern=["/example/bin/integrity-client", "--json", "doctor"], decision="prompt")
prefix_rule(pattern=["/example/bin/integrity-client", "--json", "search", "--type", "skill"], decision="prompt")
```

A matching rule can prompt before a sandbox attempt. Trailing arguments
also match. A persistent allow decision would let the matching program
run outside the sandbox without a fresh review, including after a binary
upgrade or origin change. It cannot restrict access to a single DNS name,
credential or XDG subtree. Avoid broad executable, remote, interpreter and
shell rules. No permanent rule is required by the client.

## Editor recovery and coordination

Serialize policy edits with import, publication and reactivation. Manifest
hashes do not bind delivery policy. An intermediate change and reversal can
go undetected. A final read cannot lock membership or close the interval
before a write. If a response reports policy_changed_after_write, inspect
the actual committed state before proceeding. Previously downloaded files
remain local even when distribution stops.

Under the private state directory, imports/JOURNAL.json records each attempt
with the selected file hashes, title digest, policy, IDs, pending path and
observed paths. Acknowledged uploads appear in uploaded. A matching read
after a lost response may appear only in observed_paths. If journal_error is
set, or the process died, treat the last entry as incomplete. Compare with
the server using the [Editor procedure](../manual/README.md#remote-editor).
Protect these records as confidential metadata. Keep until reconciliation
and remove under local retention rules. Activity log rotation excludes them.
