# Integrity products

- [Integrity Server](README.md) provides the web workspace, REST v1
  and optional MCP delivery and separately enabled management.
  Review the [0.5.0 assessment](security/server/0.5.0.md) before upgrading.
  Use its GHCR image and server-specific security guidance.
- [Integrity Client](client/PACKAGE.md) provides a Python SDK, CLI and per-user
  package management. See [installation](client/HOWTO.md), [CLI and SDK](client/docs/manual/README.md),
  [operations](client/docs/ops/README.md), [security](client/SECURITY.md)
  and [license](client/LICENSE).
- Review [compatibility](COMPATIBILITY.md), the [client release index](client/releases.json)
  and [0.1.0 notes](client/releases/0.1.0/RELEASE_NOTES.md).

- [Client 0.2.0](https://github.com/MicPoDa/integrity-docs/releases/tag/client-v0.2.0) supports management on Servers 0.4.0 and 0.5.0. Review the [security report](security/client/0.2.0.md) before upgrading.
- [Client 0.1.2](https://github.com/MicPoDa/integrity-docs/releases/tag/client-v0.1.2) selects REST v1 capabilities independently of the Server release number. Read the [upgrade notes](client/releases/0.1.2/RELEASE_NOTES.md) before upgrading the Server.
- [0.1.1 notes](client/releases/0.1.1/RELEASE_NOTES.md) cover the coordinated REST change. The [published wheel](https://github.com/MicPoDa/integrity-docs/releases/tag/client-v0.1.1) passed isolated verification with both released images after the notes were frozen.

- [Security](SECURITY.md) and [third-party notices and corresponding source](THIRD-PARTY-NOTICES.md)
- [Server releases](server/releases.json) and [release notes](RELEASE_NOTES.md)
