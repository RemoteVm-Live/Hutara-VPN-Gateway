# ADR-0002: Provider-neutral adapter and Mozilla authorization boundary

- **Status:** Accepted
- **Date:** 2027-01-02

## Context

The product requires a provider transport, but the proposed Firefox built-in VPN integration is described through third-party source code rather than an established public developer API.

## Decision

Define a provider-neutral interface and use a mock provider for development and tests. Do not implement Mozilla-specific private authentication, Guardian entitlement, ProxyPass, device registration, first-party client identity, or undocumented API flows unless Mozilla provides explicit authorization or a supported public interface.

Do not imitate the first-party Firefox client identity or register this application as Firefox's built-in VPN.

## Consequences

- Provider integration is a Phase 0 gate.
- Core, TUN, routing, DNS, and Gateway work can be tested with a mock provider.
- If Mozilla authorization is unavailable, select a provider with a documented third-party client protocol or use a provider-independent proxy transport.
- Do not store Mozilla account passwords.
