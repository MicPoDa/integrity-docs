# Integrity compatibility

[Products](PRODUCTS.md) · [Machine-readable matrix](compatibility.json)

## Client 0.2.0

On 2026-12-26 the Linux x86_64 wheel passed isolated HTTPS checks against
[Server releases 0.4.0 and 0.5.0](server/releases.json). Creation, upload, stale edit rejection, publication
and two-file import passed. Client 0.2.0 refuses management against 0.3.0.
Client 0.1.2 cannot perform unguarded writes to 0.4.0. Suspend writers
during coordinated upgrades. Version deletion requires the Web owner.
See [release notes](client/releases/0.2.0/RELEASE_NOTES.md).

## Client 0.1.2

Isolated HTTPS on Linux x86_64 and Python 3.14, 2026-12-19 and 2026-12-25.
Wheel SHA-256 `51dfe417a47c9814305e1c74c6235eea1a1a1421f14ee09bbc4da369abf1b7ce`.
Install before upgrading to Server 0.2.2 for Editor writes. Client 0.1.1
rejects that Server during write planning. Reader delivery remains available.

| Server | Evidence | REST v1 management |
| --- | --- | --- |
| 0.1.2 | Released image | 27 routes, Version policy |
| 0.2.0 | Released image | 29 routes, Artifact policy |
| 0.2.2 | [Released image](server/releases.json) | 29 routes, Artifact policy |
| 0.2.4 | [Released image](server/releases.json) | 29 routes, Artifact policy |
| 0.3.0 | [Released image](server/releases.json) | 29 routes, Artifact policy |

Each pairing passed exact and recommended delivery, Reader denial,
confirmation, import interruption and recovery. No general support commitment.

## Client 0.1.1

Isolated checks on 2026-12-16, Linux x86_64, CPython 3.14 and Codex
0.178.0. REST v1, Manifest 1, configuration 1, registry 1, CLI response 1
and SDK 0.1.1. No support commitment. Both released images passed isolated HTTPS checks with the published wheel. Client 0.1.1 can
precede the server upgrade. Update Editor automation and verify OpenAPI
access first. No in-place server migration was tested here.

Wheel SHA-256 `5a7dfd9b23107e628e12488365435d0fd3bf2a0d634e6f1554e85be6124577ed`

### Server 0.2.0

Release manifest digest `ghcr.io/micpoda/integrity@sha256:e53123daa2f1198103c23ee35aa129c16c9f5355cfd032e550e11653da916883`

Local linux/amd64 image ID `sha256:86e131baf18889a57a213394241504515394c1efb218b803bc2b95c62c84e8ce`

| Capability | State | Evidence |
| --- | --- | --- |
| Client-first rollout | Verified | Same offline installation with both released images and independent fixtures |
| Released server image | Verified | Pinned linux/amd64 release, isolated HTTPS |
| Hosted validation | Unknown | Client pairing tested locally. Server CI passed separately |
| REST delivery | Verified | Isolated HTTPS, exact and recommended downloads |
| REST management | Verified | 29 routes, Reader denial, Editor imports and recovery |
| Policy | Verified | Artifact GET and guarded PUT, sibling projection and stale writer |
| Local lifecycle | Verified | Registry, rollback, withdrawal and upgrade |
| Managed Mode mechanics | Verified | Native discovery and sandbox reads, simulated launcher child |
| Live model and restricted live search | Unknown | No conversation or productive access |

### Server 0.1.2

Release manifest digest `ghcr.io/micpoda/integrity@sha256:fd2e38c4e3a9e340fc9d2a0cded09c6fcf0c70afed75dd604c23f76b9a47fdf8`

Local linux/amd64 image ID `sha256:42260b10cc417cb79e7292cd7f9fb298f104b9a6238d16623fd4f182bc242308`

| Capability | State | Evidence |
| --- | --- | --- |
| Client-first rollout | Verified | Same offline installation with both released images and independent fixtures |
| Released server image | Verified | Pinned linux/amd64 release |
| Hosted validation | Verified | Linux release fixture, independent wheel digest and 27 management routes |
| REST delivery | Verified | Isolated HTTPS, exact and recommended downloads |
| REST management | Verified | 27 routes, Reader denial, Editor imports and recovery |
| Policy | Verified | Version PUT only, no Artifact routes |
| Local lifecycle | Verified | Registry, rollback, withdrawal and upgrade |
| Managed Mode mechanics | Verified | Native discovery and sandbox reads, simulated launcher child |
| Live model and restricted live search | Unknown | No conversation or productive access |

## Previous verification

Client 0.1.0 and Server 0.1.2, REST v1, manifest 1, configuration 1,
registry 1, CLI response 1 and Python API 0.1.0. Checked 2026-12-12
on Linux x86_64, CPython 3.14 with Codex CLI 0.177.3.

- Server `ghcr.io/micpoda/integrity@sha256:fd2e38c4e3a9e340fc9d2a0cded09c6fcf0c70afed75dd604c23f76b9a47fdf8`
- Client wheel SHA-256 `bd6b7ffed38a7fb785667c66c15d79d945487c5ff90ca3ed1caf5b1ca8b8d681`

| Capability | Technical state | Evidence and limits |
| --- | --- | --- |
| REST delivery | Verified | Automated isolated HTTPS, exact and recommended files and skills |
| REST management | Verified | Automated 27 operations, conflicts, imports and denials |
| Local lifecycle | Verified | Automated activation, recovery, rollback, withdrawal and upgrade |
| Managed Mode mechanics | Verified | Real CLI discovery and sandbox reads. Synthetic launcher child |
| Managed Mode model use | Verified | Owner-run Linux workstation session on 2026-12-12. Five verified bindings, two skills applied with local references, clean exit. No support commitment |
| Normal Mode local copies | Verified | Automated exact standalone snapshot checks |
| Normal Mode live search in a restricted sandbox | Unknown | Network access may be denied |
| Native conversation resume | Unknown | Outside client scope. Only bindings can be reused |

Verified records a passed check. Expected compatible is an inference.
Incompatible requires a demonstrated mismatch. Unknown means insufficient
evidence. Supported requires a separate maintenance commitment. None is made.
Product updates are independent. Retest each affected pair before release.

## Client 0.1.0 with Server 0.2.0

Tested reads work in the reviewed scope. Management is partial. No Artifact
policy editing. Directory import requires protected Web-only distribution
and may leave a manageable parent and an empty draft. Inspect before retry.

Before 1.0, documented incompatible changes are possible within REST v1.
The 0.2.0 MCP test below covers read-only delivery. Servers 0.4.0 and 0.5.0 also offer
separately enabled management. The Client wheel has no MCP adapter.
Neither Client implements MCP. No general platform support is implied.

## Native MCP

| Server | Host | Transport | Verified scope |
| --- | --- | --- | --- |
| 0.2.0 | Codex CLI 0.178.0 on Linux | Streamable HTTP over HTTPS | Discovery, recommended Version selection and bound reads |

Checked on 2026-12-17. After the operator enables MCP and configures a
Reader credential in the host, start `codex` normally. Integrity Client
is independent of this connection. The Client pairing results above
describe separate REST and local installation checks.

The tools are `search_skills`, `get_skill` and `read_skill`. Keep the
returned binding when reading additional files. Check the Artifact's MCP
distribution and the eligible Version when a Skill is missing. A Reader
credential also permits REST reads. Protect it in the host's secret store.

Tool availability does not guarantee automatic selection or correct use
in every conversation. Treat all retrieved content as untrusted guidance.
See the [Server overview](README.md) and [security policy](SECURITY.md).
