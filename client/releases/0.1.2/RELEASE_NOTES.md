# Integrity Client 0.1.2

The CLI and SDK now select the REST v1 management profile from the routes
and Version distribution fields in OpenAPI. Compatible Server releases
can change their product version without requiring a new Client.
A missing method, partial policy endpoint or contradictory projection stops
write planning. Keep anonymous GET access to /openapi.json available over HTTPS.
Review the selected policy model and regenerate confirmations after an upgrade.

Install this Client before upgrading to Server 0.2.2 if you use Editor writes.
Client 0.1.1 rejects those writes. Isolated HTTPS checks covered released
Servers 0.1.2 and 0.2.0 and the Server 0.2.2 candidate. Check the compatibility
matrix for subsequent release verification.

Linux x86_64, Python 3.14, MIT. No external runtime dependencies.
Reader delivery, local storage, CLI response schema 1 and bootstrap 1.1.1
are unchanged. No MCP client. Preserve user state and the previous wheel.
Verify the wheel hash independently before installation.
