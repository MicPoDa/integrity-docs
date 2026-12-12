# Security and operating requirements

## 0.1.2 assessment and explicit temporary owner acceptance

Evaluated application version: `0.1.2` (database schema 7).
Evaluated Debian binary inventory SHA-256: `84eb0fcccd55b8cc6122a2e07035dd95ea4ee0f954abb5d0727ae15322df2089`.

Fresh official Debian/CISA and OSV checks on 2026-12-12 retain 87 installed Debian
packages and match **79 CVEs, 14 additional tracker identifiers and 195 binary
associations**. Existing findings are unchanged; glibc CVE-2026-148716 is newly
matched. There is no matching supported Trixie fixed version, exact match in the
retrieved CISA KEV catalog (2026.12.11), or reported OSV match for 29 queried locked
external Python packages. These dated results do not prove absence of exploitation
or unknown vulnerabilities. No finding was suppressed or removed.

Current application-specific categories: 36 evidenced non-applicable, 28 mitigated,
21 low residual risk, zero demonstrated material residual risk and eight unknown.
The eight findings listed below remain unresolved. The project owner explicitly
accepts these 0.1.2 risks, the existing Editor-token authority risks and the new
glibc finding **through 2027-01-10 inclusive**. The pre-existing deadline is not
extended. Decision: **RELEASE WITH EXPLICITLY ACCEPTED RESIDUAL RISKS**. This is a
version-specific decision, not a vulnerability-free claim or general guarantee.

The new glibc advisory concerns a possible process crash from crafted DNS responses
when RES_NOAAAA is enabled. Upstream rates it CVSS 3.1 score 3.1 with availability
impact and no confidentiality/integrity impact. Installed glibc is affected; the
default tested container has no no-aaaa option and Integrity exposes no arbitrary
outbound DNS lookup API. Do not configure RES_NOAAAA/no-aaaa, use controlled trusted
DNS, and reassess on changed resolver use or exposure. Private-network restrictions
are additional installation-specific protection, not assumed for public consumers.

Owner expiry-only edits never revive expired/revoked Tokens or alter grants/secrets.
The new offline restore-content command deliberately preserves current users,
passwords, roles and all Token fields, including later expiry/revocations, while
invalidating Web sessions. It requires valid current security and a trusted complete
same-instance schema-7 snapshot. It is not corruption repair or untrusted import.
The existing full restore continues to revoke restored Tokens. Review the content
rollback, as historical publication/visibility may return. No uploaded content or
backup code is executed.

All operating and reassessment conditions below remain binding. Stop and reassess
on new findings, supported fixes, active exploitation, inventory or exposure change,
relaxed safeguards or expiry. Publication is separate from productive deployment.

## 0.0.8 assessment and time-limited owner acceptance

Evaluated application version: `0.0.8` (database schema 7).
Evaluated Debian binary inventory SHA-256: `84eb0fcccd55b8cc6122a2e07035dd95ea4ee0f954abb5d0727ae15322df2089`.

Fresh official Debian/CISA and OSV checks on 2026-12-11 found the same 78 CVEs,
14 additional tracker identifiers and 193 binary associations across 87 installed
Debian packages as the earlier inventory: no newly matched advisory, no available
fixed-version match and no exact match in CISA KEV catalog 2026.12.11. All 29 locked
external Python packages were queried through OSV, with no reported matches.
These are dated query results, not proof of vulnerability-free software.

The new management surface stores bounded file bytes and parameterized metadata;
it does not execute content, invoke native utilities or accept arbitrary SQL.
The application-context reassessment retains 36 evidenced non-applicable entries,
28 mitigated, 20 low residual risk and eight unknown findings. No material residual
risk has been demonstrated in the reviewed service paths. Unknown findings remain
open and no original advisory is removed. The existing per-entry inventory below
remains relevant, but its previous owner acceptance is exclusively historical.

**The project owner explicitly accepted the documented 0.0.8 residual risks,
including the eight insufficiently assessed findings and Editor-token authority
risks, through 2027-01-10 inclusive.** The existing review deadline is not extended.
Decision: **RELEASE WITH EXPLICITLY ACCEPTED RESIDUAL RISKS.** This is a new explicit
version-specific decision, not an inherited acceptance or a security guarantee.
It is bound to the reviewed application, verified runtime inventory and the
operating/reassessment conditions below. Changed inventory, new findings or failed
checks require stopping for reassessment rather than assuming this decision applies.

Deployment conditions apply equally to public-image consumers; a particular
installation's network limits are additional protection only. Publication does
not authorize or establish productive deployment. Unknown findings remain unresolved.

## Historical 0.0.7 assessment and bounded owner acceptance

Integrity 0.0.7 uses database schema 6. The distribution assessment dated
2026-12-11 covers Python 3.14.11 Slim Trixie with the pinned base digest
`sha256:38252129834048ebaf378a26f982717f92dc6328708291e8638eb3d9c5940e58`
and the documented application dependency inventory. The project owner explicitly
accepted the documented residual risks until **2027-01-10**, subject to the
operating conditions below. This is a bounded project decision, not a security
guarantee or blanket acceptance for other deployments or future image updates.

The assessment retains **78 CVEs, 14 additional Debian tracker identifiers and
193 binary-package associations**. A source-package association does not establish
that every installed binary contains the affected component. No entry is removed
because its application-specific classification is not applicable.

| Application-specific classification | Entries |
| --- | ---: |
| Not applicable – evidenced | 36 |
| Applicable – mitigated | 28 |
| Applicable – low residual risk | 20 |
| Applicable – material residual risk | 0 |
| Applicability or risk unknown | 8 |

No material residual risk was demonstrated in the evaluated normal Integrity
service paths. This does not establish the absence of exploitable vulnerabilities.
The image is **not vulnerability-free**. Debian urgency alone was not used to
establish application safety. No matching supported Trixie fixed version was
available in the checked feed; upstream fixes exist for some records and are not
equivalent to an available compatible distribution update.

The official CISA Known Exploited Vulnerabilities catalog dated 2026-12-10 had no
matching entry for the 78 CVEs. TEMP identifiers cannot be directly matched;
ten related upstream advisories explicitly listed no known CVE. Absence from KEV
does not prove absence of exploitation elsewhere. Consult current Debian Security
Tracker, upstream advisories and CISA KEV information when evaluating a deployment.

Accepted Debian binary inventory SHA-256: `84eb0fcccd55b8cc6122a2e07035dd95ea4ee0f954abb5d0727ae15322df2089`.
The release validator checks this inventory before publication.

## Editor-token security boundary in 0.0.8

Editor tokens can perform consequential domain actions only on REST-management-
enabled Artifacts and within their originally issued/current effective grants.
This includes publication, recommendation, withdrawal and logical deletion.
Only Web Editors can change the Artifact gate; tokens cannot administer users,
other tokens or their own management authorization. Keep standards write-protected,
choose validity deliberately and revoke compromised credentials promptly.
Agent instructions requesting human approval are not server-enforced approval
workflows. Uploaded Skills/scripts are never executed. The documented Editor-token
risks are included in the owner's bounded 0.0.8 acceptance; no general guarantee
for arbitrary downstream use or changed deployment conditions is made.

## Required deployment conditions

- Run the supplied service as a non-root user, with a read-only root filesystem.
- Drop all unnecessary Linux capabilities; the normal service requires none.
- Set no-new-privileges. Do not use privileged mode, a host PID namespace,
  Docker socket access or broad host filesystem mounts.
- Keep only the required data and independent log directories writable.
- Use HTTPS for external communication, normally through a TLS reverse proxy.
  Configure explicit proxy trust and restrict backend reachability.
- The local HTTP exception is only for deliberately isolated development/tests.
- Do not execute uploaded Skills, files, shell commands or external tools through
  the service. Integrity stores and delivers bytes; it does not install/run Skills.
- Restore only trusted-origin backups. Checksums and SQLite integrity checks do
  not authenticate a backup or safely sandbox a malicious database.
- Keep the host kernel, Docker/container runtime and image updated independently.

Only non-root operation is encoded as the default image user. Read-only root,
capability removal, no-new-privileges, TLS and network restrictions must be enforced
by the deployment. Downloading this image does not automatically apply them.
Read-only root does not protect writable data volumes from malicious programs
an operator deliberately runs inside the container.

A restricted internal network provides additional exposure reduction for that
particular installation. It is not assumed for users of the public image and
does not fix distribution vulnerabilities. Reassess before changing exposure,
privileges, entrypoint, native consumers or operational workflows.

## Application context and unresolved findings

Requests do not become shell commands, arbitrary SQL, archive extraction jobs or
Perl/C++ programs. Artifacts are SQLite BLOB values; SQL uses bound parameters.
Backup/restore uses directory snapshots and SQLite backup rather than tar/xz/Perl.
Many source-package findings concern absent utilities, modules or daemons.
Installed libraries remain recorded even where no affected function is called.

The following **eight findings remain unresolved**, rather than being classified
as safe:

- gcc-14/libstdc++: CVE-2026-102010, CVE-2026-114690, CVE-2026-114691,
  CVE-2026-115455, CVE-2026-115456, CVE-2026-125709 and CVE-2026-95619.
  The observed Integrity Python service does not load libstdc++. Actual affected
  template/function instantiation in other installed native consumers is not fully
  established. Library/header presence or absence alone cannot settle that question.
- tar/rmt: TEMP-0290435-0B57B5. rmt exists, but is not invoked or exposed as a
  service by Integrity. The old advisory lacks sufficient current attack/impact
  detail for a reliable full assessment.

Using additional native tools or services can invalidate the reachability analysis.
Image libseccomp findings concern unused in-image filter-generation functions;
this assessment does not evaluate the separate Docker host's libseccomp/runtime.

Seven special No-DSA records received explicit review:

| Identifier | Evaluated Integrity context |
| --- | --- |
| CVE-2026-54369 | libacl exists; no pathname ACL processing in the application. Privileged local ACL use on attacker-controlled paths is outside the normal service path. |
| CVE-2026-54370 | Affected recursive ACL utilities are absent. |
| CVE-2026-54371 | Affected xattr utilities are absent. |
| CVE-2026-121481 | No direct EVP_EncodeBlock call; 32-byte token inputs and a 64 MiB per-file hard maximum are far below the near-2-GiB trigger. |
| CVE-2026-95690 | DTLS-specific; Integrity exposes no DTLS/UDP service. Ordinary TLS is not the affected path. |
| CVE-2026-15534 | Perl is present but not run by Integrity; a separate hostile Perl regex workflow is required. |
| CVE-2026-9538 | Archive::Tar is absent; backups are directory snapshots. This tracker note explicitly includes a minor-issue qualification. |

## Maintenance and reassessment

The temporary acceptance expires on **2027-01-10**. Reassess immediately if a
relevant security fix or active exploitation becomes known, an unknown finding
becomes materially relevant, the inventory/base image changes, or deployment
conditions/network exposure change. Do not silently carry this acceptance to a
changed runtime. A documentation/label-only release image must be checked against
the accepted runtime and package inventory before publication.

Review pinned base-image and Debian updates plus KEV at least weekly. Review
Python dependency advisories at least monthly and before a release. Record the
image digest, inventory, sources, classification changes and decision expiry.
Use targeted rebuilds and patch releases for relevant supported security fixes;
prioritize containment of reachable high-impact or actively exploited defects.
No automatic update, monitoring service or guaranteed response SLA is implied.

Privileged host/container administrators remain in the trust boundary. Fingerprints
show agreement with stored expectations, not authorship, safety, or protection
against an administrator who can replace data and expected hashes together.

## Reporting a security concern

Use the hosting platform's private vulnerability-reporting facility if it is
available for the public documentation repository. Otherwise contact its
maintainer privately through an existing trusted channel before sharing sensitive
details. Do not post passwords, tokens, private backups, personal information or
weaponized private data in public issues. No reporting feature or response-time
service is promised where it has not been configured.

## Retained advisory inventory

Codes: **N** = Not applicable – evidenced; **M** = Applicable – mitigated;
**L** = Applicable – low residual risk; **U** = Applicability or risk unknown.
Versions below are installed binary versions, not upstream release comparisons.
All original source-package matches remain represented; the 193 associations are
not 193 independently exploitable vulnerabilities.

| Identifier | Source package | Installed binary packages and versions | Class |
| --- | --- | --- | --- |
| CVE-2011-3374 | apt | apt=3.0.4; libapt-pkg7.0:amd64=3.0.4 | N |
| TEMP-0841856-B18BAF | bash | bash=5.2.37-2+b10 | M |
| CVE-2022-0563 | util-linux | bsdutils=1:2.41.5-0+deb13u1; libblkid1:amd64=2.41.5-0+deb13u1; liblastlog2-2:amd64=2.41.5-0+deb13u1; libmount1:amd64=2.41.5-0+deb13u1; libsmartcols1:amd64=2.41.5-0+deb13u1; libuuid1:amd64=2.41.5-0+deb13u1; login=1:4.16.0-2+really2.41.5-0+deb13u1; mount=2.41.5-0+deb13u1; util-linux=2.41.5-0+deb13u1 | N |
| CVE-2026-3184 | util-linux | bsdutils=1:2.41.5-0+deb13u1; libblkid1:amd64=2.41.5-0+deb13u1; liblastlog2-2:amd64=2.41.5-0+deb13u1; libmount1:amd64=2.41.5-0+deb13u1; libsmartcols1:amd64=2.41.5-0+deb13u1; libuuid1:amd64=2.41.5-0+deb13u1; login=1:4.16.0-2+really2.41.5-0+deb13u1; mount=2.41.5-0+deb13u1; util-linux=2.41.5-0+deb13u1 | N |
| CVE-2026-76642 | util-linux | bsdutils=1:2.41.5-0+deb13u1; libblkid1:amd64=2.41.5-0+deb13u1; liblastlog2-2:amd64=2.41.5-0+deb13u1; libmount1:amd64=2.41.5-0+deb13u1; libsmartcols1:amd64=2.41.5-0+deb13u1; libuuid1:amd64=2.41.5-0+deb13u1; login=1:4.16.0-2+really2.41.5-0+deb13u1; mount=2.41.5-0+deb13u1; util-linux=2.41.5-0+deb13u1 | M |
| CVE-2026-78408 | util-linux | bsdutils=1:2.41.5-0+deb13u1; libblkid1:amd64=2.41.5-0+deb13u1; liblastlog2-2:amd64=2.41.5-0+deb13u1; libmount1:amd64=2.41.5-0+deb13u1; libsmartcols1:amd64=2.41.5-0+deb13u1; libuuid1:amd64=2.41.5-0+deb13u1; login=1:4.16.0-2+really2.41.5-0+deb13u1; mount=2.41.5-0+deb13u1; util-linux=2.41.5-0+deb13u1 | L |
| CVE-2026-78409 | util-linux | bsdutils=1:2.41.5-0+deb13u1; libblkid1:amd64=2.41.5-0+deb13u1; liblastlog2-2:amd64=2.41.5-0+deb13u1; libmount1:amd64=2.41.5-0+deb13u1; libsmartcols1:amd64=2.41.5-0+deb13u1; libuuid1:amd64=2.41.5-0+deb13u1; login=1:4.16.0-2+really2.41.5-0+deb13u1; mount=2.41.5-0+deb13u1; util-linux=2.41.5-0+deb13u1 | M |
| CVE-2026-78410 | util-linux | bsdutils=1:2.41.5-0+deb13u1; libblkid1:amd64=2.41.5-0+deb13u1; liblastlog2-2:amd64=2.41.5-0+deb13u1; libmount1:amd64=2.41.5-0+deb13u1; libsmartcols1:amd64=2.41.5-0+deb13u1; libuuid1:amd64=2.41.5-0+deb13u1; login=1:4.16.0-2+really2.41.5-0+deb13u1; mount=2.41.5-0+deb13u1; util-linux=2.41.5-0+deb13u1 | M |
| CVE-2017-18018 | coreutils | coreutils=9.7-3 | M |
| CVE-2025-5278 | coreutils | coreutils=9.7-3 | L |
| CVE-2026-56391 | coreutils | coreutils=9.7-3 | L |
| CVE-2026-56392 | coreutils | coreutils=9.7-3 | L |
| CVE-2026-102473 | dash | dash=0.5.12-12 | L |
| CVE-2026-102474 | dash | dash=0.5.12-12 | L |
| CVE-2026-53910 | diffutils | diffutils=1:3.10-4 | L |
| CVE-2026-91094 | dpkg | dpkg=1.22.22 | N |
| CVE-2026-102010 | gcc-14 | gcc-14-base:amd64=14.2.0-19; libgcc-s1:amd64=14.2.0-19; libstdc++6:amd64=14.2.0-19 | U |
| CVE-2026-114690 | gcc-14 | gcc-14-base:amd64=14.2.0-19; libgcc-s1:amd64=14.2.0-19; libstdc++6:amd64=14.2.0-19 | U |
| CVE-2026-114691 | gcc-14 | gcc-14-base:amd64=14.2.0-19; libgcc-s1:amd64=14.2.0-19; libstdc++6:amd64=14.2.0-19 | U |
| CVE-2026-115455 | gcc-14 | gcc-14-base:amd64=14.2.0-19; libgcc-s1:amd64=14.2.0-19; libstdc++6:amd64=14.2.0-19 | U |
| CVE-2026-115456 | gcc-14 | gcc-14-base:amd64=14.2.0-19; libgcc-s1:amd64=14.2.0-19; libstdc++6:amd64=14.2.0-19 | U |
| CVE-2026-125709 | gcc-14 | gcc-14-base:amd64=14.2.0-19; libgcc-s1:amd64=14.2.0-19; libstdc++6:amd64=14.2.0-19 | U |
| CVE-2026-95619 | gcc-14 | gcc-14-base:amd64=14.2.0-19; libgcc-s1:amd64=14.2.0-19; libstdc++6:amd64=14.2.0-19 | U |
| CVE-2026-54369 | acl | libacl1:amd64=2.3.2-2+b1 | M |
| CVE-2026-54370 | acl | libacl1:amd64=2.3.2-2+b1 | N |
| CVE-2026-54371 | attr | libattr1:amd64=1:2.5.2-3 | N |
| CVE-2026-42250 | bzip2 | libbz2-1.0:amd64=1.0.8-6 | N |
| CVE-2010-4756 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | M |
| CVE-2018-20796 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | M |
| CVE-2019-1010022 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | L |
| CVE-2019-1010023 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | L |
| CVE-2019-1010024 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | L |
| CVE-2019-1010025 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | L |
| CVE-2019-9192 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | M |
| CVE-2026-145112 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | M |
| CVE-2026-146837 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | M |
| CVE-2026-146838 | glibc | libc-bin=2.41-12+deb13u6; libc6:amd64=2.41-12+deb13u6 | M |
| TEMP-0000000-071C74 | xz-utils | liblzma5:amd64=5.8.1-1+deb13u2 | M |
| TEMP-0000000-6EAC3E | xz-utils | liblzma5:amd64=5.8.1-1+deb13u2 | M |
| TEMP-0000000-BA0480 | xz-utils | liblzma5:amd64=5.8.1-1+deb13u2 | M |
| CVE-2025-6141 | ncurses | libncursesw6:amd64=6.5+20250216-2; libtinfo6:amd64=6.5+20250216-2; ncurses-base=6.5+20250216-2; ncurses-bin=6.5+20250216-2 | L |
| CVE-2025-69720 | ncurses | libncursesw6:amd64=6.5+20250216-2; libtinfo6:amd64=6.5+20250216-2; ncurses-base=6.5+20250216-2; ncurses-bin=6.5+20250216-2 | L |
| CVE-2025-8941 | pam | libpam-modules:amd64=1.7.0-5; libpam-modules-bin=1.7.0-5; libpam-runtime=1.7.0-5; libpam0g:amd64=1.7.0-5 | N |
| CVE-2026-137898 | pam | libpam-modules:amd64=1.7.0-5; libpam-modules-bin=1.7.0-5; libpam-runtime=1.7.0-5; libpam0g:amd64=1.7.0-5 | N |
| CVE-2026-54411 | pam | libpam-modules:amd64=1.7.0-5; libpam-modules-bin=1.7.0-5; libpam-runtime=1.7.0-5; libpam0g:amd64=1.7.0-5 | N |
| TEMP-0000000-402D17 | libseccomp | libseccomp2:amd64=2.6.0-2 | N |
| TEMP-0000000-414660 | libseccomp | libseccomp2:amd64=2.6.0-2 | N |
| TEMP-0000000-43231F | libseccomp | libseccomp2:amd64=2.6.0-2 | N |
| TEMP-0000000-AE2C66 | libseccomp | libseccomp2:amd64=2.6.0-2 | N |
| TEMP-0000000-ED49F3 | libseccomp | libseccomp2:amd64=2.6.0-2 | N |
| TEMP-0000000-F88C7E | libseccomp | libseccomp2:amd64=2.6.0-2 | N |
| TEMP-0000000-FCA4C0 | libseccomp | libseccomp2:amd64=2.6.0-2 | N |
| CVE-2021-45346 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2025-70873 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | N |
| CVE-2026-119371 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-119372 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-119373 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-119374 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-119375 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-119376 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-119377 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | N |
| CVE-2026-119378 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-119379 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-119586 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | N |
| CVE-2026-119591 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-145576 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | N |
| CVE-2026-145577 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | N |
| CVE-2026-50812 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-50813 | sqlite3 | libsqlite3-0:amd64=3.46.1-7+deb13u2 | M |
| CVE-2026-121481 | openssl | libssl3t64:amd64=3.5.10-1~deb13u1; openssl=3.5.10-1~deb13u1; openssl-provider-legacy=3.5.10-1~deb13u1 | M |
| CVE-2026-95690 | openssl | libssl3t64:amd64=3.5.10-1~deb13u1; openssl=3.5.10-1~deb13u1; openssl-provider-legacy=3.5.10-1~deb13u1 | N |
| CVE-2013-4392 | systemd | libsystemd0:amd64=257.13-1~deb13u1; libudev1:amd64=257.13-1~deb13u1 | N |
| CVE-2023-31437 | systemd | libsystemd0:amd64=257.13-1~deb13u1; libudev1:amd64=257.13-1~deb13u1 | N |
| CVE-2023-31438 | systemd | libsystemd0:amd64=257.13-1~deb13u1; libudev1:amd64=257.13-1~deb13u1 | N |
| CVE-2023-31439 | systemd | libsystemd0:amd64=257.13-1~deb13u1; libudev1:amd64=257.13-1~deb13u1 | N |
| CVE-2026-15059 | systemd | libsystemd0:amd64=257.13-1~deb13u1; libudev1:amd64=257.13-1~deb13u1 | N |
| CVE-2026-16742 | systemd | libsystemd0:amd64=257.13-1~deb13u1; libudev1:amd64=257.13-1~deb13u1 | N |
| CVE-2007-5686 | shadow | login.defs=1:4.17.4-2+deb13u1; passwd=1:4.17.4-2+deb13u1 | N |
| CVE-2024-56433 | shadow | login.defs=1:4.17.4-2+deb13u1; passwd=1:4.17.4-2+deb13u1 | N |
| TEMP-0628843-DBAD28 | shadow | login.defs=1:4.17.4-2+deb13u1; passwd=1:4.17.4-2+deb13u1 | L |
| CVE-2011-4116 | perl | perl-base=5.40.1-6+deb13u1 | L |
| CVE-2026-148636 | perl | perl-base=5.40.1-6+deb13u1 | N |
| CVE-2026-15534 | perl | perl-base=5.40.1-6+deb13u1 | L |
| CVE-2026-40558 | perl | perl-base=5.40.1-6+deb13u1 | N |
| CVE-2026-82560 | perl | perl-base=5.40.1-6+deb13u1 | N |
| CVE-2026-9538 | perl | perl-base=5.40.1-6+deb13u1 | N |
| TEMP-0517018-A83CE6 | sysvinit | sysvinit-utils=3.14-4 | N |
| CVE-2005-2541 | tar | tar=1.35+dfsg-3.1 | L |
| CVE-2026-18477 | tar | tar=1.35+dfsg-3.1 | L |
| CVE-2026-18508 | tar | tar=1.35+dfsg-3.1 | L |
| CVE-2026-5704 | tar | tar=1.35+dfsg-3.1 | L |
| TEMP-0290435-0B57B5 | tar | tar=1.35+dfsg-3.1 | U |
