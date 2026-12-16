# Integrity Client 0.1.1

Coordinated release with Server 0.2.0. Linux x86_64, Python 3.14,
MIT, REST v1 and zero runtime dependencies. No MCP client or adapter.
Reader delivery, registry, CLI response schema 1 and bootstrap 1.1.1 remain
unchanged. The same client can be installed before the server upgrade.
Server 0.1.2 retains Version distribution. The 0.2.0 results cover a
development image. Verification of the final release image is pending.

## Changes for Editors

- Allow anonymous GET of /openapi.json at the configured base. Writes
  require the known server version and matching management routes.
- On both servers, create-artifact, create-version, copy-version and
  import (including resume) now require confirmation. Existing governance
  actions still require it. Discard old plans. Update scripts before use.
- Review --dry-run output before supplying data.confirmation via --confirm.
  Non-interactive mode enforces the same checks. Stop on confirmation
  errors, conflicts and uncertain outcomes. Never auto-approve or replay.
- For replace-policy on 0.2.0 confirm all existing and future Versions.
  A Version edit cannot change the parent policy.
- Use policy and replace-policy on 0.2.0. Visibility and delivery apply
  to every existing and future Version. New parents start protected with
  all channels selected. Copies must assert both policy fields.
- Use --create-artifact only for new keys. Check private progress records
  before resuming by draft ID. Stop on unknown outcomes. Serialize policy
  changes with publication and reactivation.

See the [Editor guide](https://github.com/MicPoDa/integrity-docs/blob/main/client/docs/manual/README.md#remote-editor)
and [upgrade and rollback](https://github.com/MicPoDa/integrity-docs/blob/main/client/HOWTO.md).
Keep a verified prior wheel and private state backup. Do not use 0.1.0
imports against 0.2.0. No support commitment.
