# Security boundaries

Client 0.2.0 blocks incompatible management writes. Use the paired
Server 0.4.0 contract and review each revision conflict before resubmitting.

Use a dedicated Reader credential for delivery and
verify the intended HTTPS origin. A matching hash proves consistency with a
manifest. It cannot establish skill safety or publisher identity.

Private file modes restrict other accounts. Processes running as the same user
may read or replace files, inspect accessible process data or act with that
user's permissions. Separate credential files alone cannot isolate an agent
from an Editor secret held by that account. For stronger separation use distinct
OS identities or a provider enforcing independent access controls.

Report issues privately to the maintainer with synthetic examples. Omit tokens,
private artifact data and local infrastructure details.

Local registry checksums detect accidental corruption. A process with the
same user privileges can replace records, modify files, bypass the client
or retain private copies. Treat the whole store, including credential
fingerprints and session homes, as sensitive. Never execute unreviewed content.
Session references are cooperative. Withdrawal blocks managed paths and future
regular use. It cannot revoke already open descriptors, erase a process's
memory, recall other copies or terminate an independent consumer.

## Editor exposure

Only use an Editor credential in a trusted, explicitly authorized environment.
An Editor can publish, withdraw, delete and change distribution on every
management-enabled artifact in scope. Review the origin, identity and full
plan before confirming. The confirmation fingerprint is reproducible. It
prevents an accidental stale invocation, but anyone with the token can call
the server directly. Never supply it to untrusted agents. Use short lifetimes,
separate OS accounts and server-side revocation for suspected exposure.

Treat metadata, plans, file lists and output as confidential. Inspect every
selected file in a clean workspace. Name and content filters cannot identify
all embedded secrets or determine intent. Never point an import at a credential
store. Server-provided instructions and downloads are untrusted data.

## Optional agent access

Verify the wheel and inspect the bootstrap before installation. It becomes
discoverable by other local sessions too. Review the executable on PATH,
native skills, configuration and instruction sources separately. A verified
snapshot may still contain malicious instructions. Treat it as data subject
to host instruction priority, approvals and sandbox rules. Never grant access
to credentials, execute embedded scripts automatically or widen permissions
to resolve a blocked read.

The launcher uses Reader operations only. The session handle selects paths,
it grants no authority. The model must never receive credential files or
values. A same-user process with file access can still read either provider
slot or modify files after inspection. Use a separate account without Editor
credentials or an independently enforcing provider for strong separation.
Bootstrap instructions and local confirmations cannot enforce that boundary.
