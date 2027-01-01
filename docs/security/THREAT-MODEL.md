# Threat Model — Hutara VPN Gateway

**Status:** Initial baseline; to be refined before runtime implementation.

## Security objectives

1. Protect provider credentials and session tokens.
2. Prevent unauthorized local or LAN use of the proxy/gateway.
3. Prevent unintended DNS, IPv4, or IPv6 bypass in VPN-only mode.
4. Make normal-internet fallback explicit and observable.
5. Prevent untrusted updates and dependency substitution.
6. Recover network configuration safely after service failure or uninstall.

## Assets

- Provider access and refresh tokens.
- Provider session state and configuration.
- Local proxy credentials.
- Windows Service IPC authorization.
- Routing, DNS, firewall, and NAT policy.
- Update signing key and release artifacts.
- Diagnostic logs and crash reports.

## Trust boundaries

- UI process (unprivileged) ↔ privileged Windows Service.
- Windows Service ↔ kernel networking / TUN driver.
- Localhost ↔ LAN listeners.
- Host Wi-Fi ↔ VPN transport ↔ Ethernet downstream.
- Build system ↔ dependency registries ↔ release artifacts.
- Provider account ↔ provider control-plane API.

## Threats and controls

| Threat | Impact | Required controls |
|---|---|---|
| Token theft from disk | Account compromise | DPAPI; restrictive ACL; no plaintext exports |
| Password capture/storage | Account compromise | Never persist provider password; browser authorization only if officially supported |
| IPC abuse | Privilege escalation / route changes | Named Pipe ACL, peer identity checks, typed commands, strict validation |
| LAN proxy exposure | Unauthorized proxy use | Loopback by default; explicit LAN enablement; authentication; no WAN listener |
| DNS leak | ISP sees DNS queries | Explicit DNS policy; leak tests in each mode |
| IPv6 bypass | Traffic escapes tunnel | Tunnel IPv6 or block it by policy; test independently |
| VPN disconnect in fail-open | Normal ISP egress | Explicit opt-in, prominent status, audit event, clear mode indicator |
| VPN disconnect in VPN-only | Loss of connectivity | Fail-closed firewall policy; recovery path documented |
| Route/ICS corruption | Loss of host connectivity | Snapshot/rollback, bounded changes, no destructive cleanup |
| Malicious dependency | Code execution / credential theft | Pinning, audit, SBOM, provenance, minimal dependencies |
| Malicious update | Full compromise | Signed manifest and binary, key separation, rollback protection |
| Admin compromise | Full system compromise | Out of scope for complete prevention; document limitation |

## Security invariants

- No password persistence.
- No secret in logs, telemetry, crash dumps, or support bundles.
- No public or WAN-bound management interface.
- No automatic fallback without an explicit configured policy.
- No claim of VPN protection unless route, DNS, and egress checks pass.
- No removal of routes/firewall rules not owned by this application.
- Uninstall must restore only state that the application can prove it created.
- Provider authorization must be documented; no private entitlement bypass or first-party identity impersonation.

## Required security tests

- IPC access from a different local user.
- Local proxy access without credentials.
- LAN proxy access when LAN sharing is disabled.
- Token file ACL and DPAPI behavior.
- Secret redaction in logs and crash reports.
- DNS and IPv6 leak tests.
- VPN disconnect/reconnect under load.
- Tampered update manifest and binary.
- Dependency vulnerability scan.
- Service crash and forced termination recovery.
- Uninstall while VPN and Gateway are active.

## Residual risks

- A local Administrator can generally inspect or alter a host application.
- Provider-side behavior and availability are outside Hutara's control.
- Fail-open intentionally permits non-VPN egress during provider failure.
- Windows networking behavior can vary by Windows build, adapter driver, and installed security software.
