# Integrity security policy

Integrity Server and Integrity Client have independent release histories.
Review security quarterly, before each publication and promptly when
relevant advisories, exploitation, exposure or dependency changes arise.
The next regular assessment is scheduled for **2027-03-31**. A relevant
event may require action earlier. This schedule provides no general
security, maintenance, response-time or support guarantee.

## Reports

| Product | Version | Scope | Register |
| --- | --- | --- | --- |
| Server | [0.1.2](security/server/0.1.2.md) | Published image, targeted review | [JSON](security/server/0.1.2.json) |
| Server | [0.2.0](security/server/0.2.0.md) | Verified release inventory | [JSON](security/server/0.2.0.json) |
| Server | [0.2.2](security/server/0.2.2.md) | Verified release and ZIP import review | [JSON](security/server/0.2.2.json) |
| Server | [0.2.4](security/server/0.2.4.md) | Verified image, System controls and migration | [JSON](security/server/0.2.4.json) |
| Server | [0.3.0](security/server/0.3.0.md) | Verified release, dependency and UI review | [JSON](security/server/0.3.0.json) |
| Server | [0.4.0](security/server/0.4.0.md) | Verified image, management and migration | [JSON](security/server/0.4.0.json) |
| Server | [0.5.0](security/server/0.5.0.md) | Verified image, renewal, ownership and Help | [JSON](security/server/0.5.0.json) |
| Client | [0.1.0](security/client/0.1.0.md) | Interoperability only | [JSON](security/client/0.1.0.json) |
| Client | [0.1.1](security/client/0.1.1.md) | Published wheel, operational risks | [JSON](security/client/0.1.1.json) |
| Client | [0.1.2](security/client/0.1.2.md) | Published wheel, operational risks | [JSON](security/client/0.1.2.json) |
| Client | [0.2.0](security/client/0.2.0.md) | Verified wheel, revision checks and operational risks | [JSON](security/client/0.2.0.json) |

Reports and JSON registers can change independently of software releases.
Use the product, version, artifact identity, review date and report revision
together. Preserve revision history. Updates never change a published digest.
Public findings describe product behavior. Local operating decisions remain
private. An unresolved finding stays unresolved after any such decision.

## Interpreting findings

- INFORMATION records expected, verified behavior without adverse impact.
- OBSERVATION records evidence that needs context or follow-up.
- DEFECT records a demonstrated departure from a requirement.
- RISK describes potential harm, exposure and remaining uncertainty.
- BLOCKER requires evidence of a violated mandatory release criterion.

Evaluate applicability, reachability and impact separately from upstream
severity. A matching version alone cannot establish exploitability.
Reproducible builds are a quality goal. Verified variations in build times,
logs and derived digests can be informational. Always verify the exact
published artifacts and their complete digests.

Do not post credentials, private deployment details or sensitive reports
publicly. Report suspected security issues privately to the maintainer.
