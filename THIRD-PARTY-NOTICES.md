# Third-party notices and source

[Products](PRODUCTS.md) · [Component and license registers](server/components/README.md) · [Image index](server/releases.json)

Integrity Server and Client are [MIT licensed](LICENSE). Client 0.1.1
ships no external runtime dependencies. The interpreter and tools installed
separately remain subject to their own terms.

## Server downloads

[Source and notice ZIP](https://github.com/MicPoDa/integrity-docs/releases/download/server-v0.2.0-sources/integrity-sources-0.2.0.zip)
· [SHA256SUMS](https://github.com/MicPoDa/integrity-docs/releases/download/server-v0.2.0-sources/SHA256SUMS)

SHA-256 `93e4fc3f2a1e4fb0d4c502ce29d5e5055160c43ad9d1776a38bb6296b46401e0`.

Use this common download for 0.0.1–0.0.3, 0.0.7, 0.0.8, 0.1.2,
0.2.0, 0.2.2, 0.2.4, 0.3.0, 0.4.0 and 0.5.0 on Linux amd64. Select the register matching your manifest.
The two earliest images stay withdrawn. Earlier recipients may use
these materials or contact the maintainer privately about missing
materials or prior offers. Availability here does not establish past delivery.

Servers 0.4.0 and 0.5.0 retain the 0.3.0 component versions and shared archive.
All 117 image notices matched, including the 11 remapped paths.

For Server 0.3.0 the Debian versions and corresponding sources remain
unchanged. Ten Python packages have new source URLs and SHA-256 values
in the register. Their notice contents match the archived copies.
The `notice_mapping` field maps each affected ZIP path to its installed
path in the new image. The rpds-py extension now shares the existing
PyO3 and PyO3 FFI 0.30.1 markers.

## Reading the registers

- The original license texts, copyright and attribution apply per component.
  Follow notices inside the ZIP. Common texts are under
  notices/image/usr/share/common-licenses. Debian license headings can
  include tests or packaging. Read the file-specific terms before reuse.
- For archive entries use the exact source member names and hashes under
  debian, legacy-debian or static. Keep all members of each source revision
  together. This includes GPL and LGPL source, packaging, patches and
  build rules. For Debian use dpkg-source -x on the matching .dsc and
  follow debian/rules with the declared build dependencies. Reinstall
  rebuilt packages with dpkg in a writable derivative and preserve
  dynamic library replacement. Modification and reverse engineering
  for debugging such changes remain permitted under applicable terms.
  Components in sqv are covered separately under static. Additional
  sources in these groups are supplied voluntarily to keep each source
  package coherent. Duplicate files are shared across versions.
- For reference entries use the recorded directory plus filename or
  exact source URL. These include permissive runtime libraries, CPython
  and Python packages. No external mirror substitutes for required
  source in the ZIP. Retain all notices, including static OpenSSL and
  libffi in Servers 0.2.0, 0.2.2, 0.2.4, 0.3.0, 0.4.0 and 0.5.0. CPython's upstream source SBOM includes optional
  components. Extra Rust notices are precautionary. Cargo resolution is
  broader than code demonstrably present in the binaries.
- Check the download with sha256sum -c SHA256SUMS in its directory,
  then extract separately and repeat the check inside the archive.
