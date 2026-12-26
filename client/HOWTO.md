# Integrity Client guide

The client wheel supports read-only delivery, local package management and explicit Editor operations on Linux with Python 3.14.
For an isolated acceptance account with a reviewed wheel, use the following
commands without root privileges. Keep the tool directory on your user PATH.

```sh
uv tool install --offline --python 3.14 ./dist/integrity_client-0.2.0-py3-none-any.whl
integrity-client --version
integrity-client --help
integrity-client paths
```

- [User guide](docs/manual/README.md) covers synthetic acceptance and automation.
- [Operations](docs/ops/README.md) describes settings and local storage.
- [Security](SECURITY.md) explains trust boundaries.

For optional Codex setup, preview `integrity-client codex setup --dry-run`.
Follow the user guide and remove the bootstrap before uninstalling the tool.

Remove the tool with `uv tool uninstall integrity-client`. User files remain.
The tool environment is isolated. Importing the API from another project
requires installing the wheel in that project's environment.

## Install a reviewed release or change versions

Choose an explicit version in the [client release index](https://github.com/MicPoDa/integrity-docs/blob/main/client/releases.json).
Confirm its compatibility, tag and SHA-256 through a trusted channel.
For Server 0.4.0 management, verify Client 0.2.0 in a new empty directory on Linux with Python 3.14 and uv:

```sh
set -eu
base=https://github.com/MicPoDa/integrity-docs/releases/download/client-v0.2.0
wheel=integrity_client-0.2.0-py3-none-any.whl
for file in "$wheel" SHA256SUMS release.json; do
    curl -fsSL --proto '=https' --proto-redir '=https' "$base/$file" -o "$file"
done
grep -E '^[0-9a-f]{64}  integrity_client-0\.2\.0-py3-none-any\.whl$' SHA256SUMS | sha256sum --strict -c -
sha256sum "$wheel"
```

Compare the displayed digest to your independently approved value before
running `uv tool install --offline --python 3.14 "./$wheel"`.
For an upgrade, stop consumers, record inventory and session status and
securely back up all reported user paths including any custom log path,
bootstrap ownership and local credentials. Keep the prior verified wheel.
Inspect `integrity-client codex status` and resolve outstanding references.
Use `uv tool install --offline --reinstall --python 3.14 "./$wheel"`.
Check version, paths, inventory, offline verification and bootstrap ownership
again before resuming. No package activation or client update runs by itself.
For compatible rollback, reinstall the previous verified wheel the same way.
Stop on incompatible state or missing ownership. Preserve both copies for
recovery and never restore stale credentials blindly. For 0.1.0 rollback, stop Editor tasks first.
Use Server 0.1.2 for that client's imports. Against Server 0.2.0 the old
importer can leave empty drafts. Retain the private import journals.
