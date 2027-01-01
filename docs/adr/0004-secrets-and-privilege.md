# ADR-0004: Secrets and privilege separation

- **Status:** Accepted
- **Date:** 2027-01-02

## Decision

- Never persist the provider account password.
- Use browser-based authorization only when the provider documents and supports it.
- Protect refresh/access tokens with Windows DPAPI and restrictive ACLs.
- Keep UI and CLI unprivileged.
- Put only required privileged networking operations in the Windows Service.
- Use Named Pipes with explicit ACLs and typed, validated commands.
- Redact credentials and sensitive response bodies from all diagnostics.
- Keep management listeners on loopback unless LAN access is explicitly enabled and authenticated.
