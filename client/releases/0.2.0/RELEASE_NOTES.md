# Integrity Client 0.2.0

Linux x86_64, CPython 3.14. For REST management upgrade together with
Server 0.4.0. Earlier servers do not support the required revision checks.
Suspend writes until the pair has been verified. Reconcile partial imports
and discard old confirmations. Save and review the Version JSON before
file or metadata edits and pass it with `--reviewed`. Read again on conflict.
Version deletion is available only to the owner in the Web workspace.

Verify the wheel against an independent SHA-256. Stop consumers and back up
local state before updating. For rollback reinstall the previous verified
wheel with its compatible server. Protect credentials from same-user access.
Previously downloaded copies survive revocation. No automatic activation.

[Installation](https://github.com/MicPoDa/integrity-docs/blob/main/client/HOWTO.md)
· [Security assessment](https://github.com/MicPoDa/integrity-docs/blob/main/security/client/0.2.0.md)
· [MIT license](https://github.com/MicPoDa/integrity-docs/blob/main/client/LICENSE)
