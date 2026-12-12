# Integrity compatibility

[Products](PRODUCTS.md) · [Machine-readable matrix](compatibility.json)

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
