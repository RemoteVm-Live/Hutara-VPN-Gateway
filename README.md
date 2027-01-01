# Hutara VPN Gateway

A Windows-first, Rust-based VPN client and LAN gateway project.

## Project status

**Phase 0 — Feasibility and security research.** No runtime implementation is approved yet.

The first release target is a low-resource Windows 10 host that receives upstream connectivity over Wi-Fi and shares a verified VPN or explicitly selected normal-internet route over Ethernet to a downstream router.

## Non-negotiable engineering rules

- Provider integration must use documented, authorized interfaces. No bypassing account eligibility, private entitlement checks, or impersonating Firefox's first-party client identity.
- Never store account passwords. Use browser-based authorization only where the provider officially supports it.
- Secrets must be protected with Windows DPAPI; diagnostics must redact credentials and traffic content.
- No routing, firewall, ICS, driver, registry, or adapter changes on the user's live machine during research.
- Fail-open must be explicit and visibly indicated; VPN-only / fail-closed must remain available.
- IPv4, IPv6, DNS, routing, and gateway forwarding must be tested independently.
- Dependencies must be pinned, license-reviewed, vulnerability-scanned, and included in an SBOM.
- Build and release artifacts must be reproducible or have documented reproducibility limitations.

## Intended topology

```text
Upstream Wi-Fi -> Windows host -> VPN/provider transport -> Internet
                              |
                              +-> LAN Gateway/NAT -> Ethernet -> Router WAN -> LAN clients
```

## Current decision

The repository is being initialized with Phase 0 evidence and Architecture Decision Records. A Firefox Account alone does not establish authorization to use Mozilla's private service APIs from an independent client. The Mozilla built-in Firefox VPN is browser-only and has a 50 GB monthly limit; Mozilla VPN is a separate device-level subscription product.

Until an officially supported and authorized provider interface is established, Mozilla-specific transport implementation is **NO-GO**. Provider-neutral Windows gateway research and mock-based architecture work may proceed.

## Documents

- [Phase 0 research index](docs/phase-0/README.md)
- [Phase 0 report](docs/phase-0/PHASE-0-REPORT.md)
- [Windows networking research](docs/phase-0/WINDOWS-NETWORKING-RESEARCH.md)
- [Threat model](docs/security/THREAT-MODEL.md)
- [Architecture decisions](docs/adr/README.md)
- [Development roadmap](docs/ROADMAP.md)

## Scope boundary

This project does not create VPN capacity, servers, or entitlements. It is a client/gateway. Provider availability, account eligibility, quotas, and terms remain controlled by the provider.
