# Architecture Decision Records

This directory records decisions that materially affect architecture, security, compatibility, and operations.

| ADR | Decision | Status |
|---|---|---|
| [0001](0001-rust-core.md) | Rust Core and modular monolith | Accepted |
| [0002](0002-provider-boundary.md) | Provider-neutral adapter; Mozilla private APIs blocked pending authorization | Accepted |
| [0003](0003-windows-gateway-backend.md) | ICS first for lab evaluation; no assumption of TUN forwarding | Proposed |
| [0004](0004-secrets-and-privilege.md) | DPAPI, no password persistence, unprivileged UI | Accepted |

New decisions must include context, alternatives, decision, consequences, security implications, and test evidence.
