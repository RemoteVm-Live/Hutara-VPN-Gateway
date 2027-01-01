# Phase 0 — Feasibility, Compatibility & Security Research

**Status:** BLOCKED for Mozilla-specific provider implementation; GO WITH LIMITATIONS for provider-neutral architecture and Windows Gateway research.  
**Research baseline:** 2027-01-02  
**Mode:** Read-only source/documentation review. No end-user machine, network, account, router, driver, firewall, route, registry, or ICS settings were changed.

## 1. Executive decision

The repository was empty at project start. A baseline README and a dedicated research branch were created to establish an auditable project history.

The target architecture is technically plausible as a Windows VPN client plus Ethernet LAN gateway. However, independent implementation of the Firefox built-in VPN service is not cleared for implementation:

- Mozilla's public support documentation describes the built-in Firefox VPN as browser-only, with a 50 GB monthly limit and staged availability.
- Mozilla VPN is a separate device-level subscription product.
- Arman is an unofficial client. Its documentation describes Firefox Account authentication, Guardian, ProxyPass, and Fastly CONNECT transports. Those implementation details do not make the interfaces public, stable, or authorized for third-party clients.
- Arman's authentication documentation describes use of Firefox's client identity/scope and registration of the program as a device named "Firefox's built-in VPN". Hutara must not reproduce first-party identity impersonation or private entitlement/device-registration behavior without explicit authorization from Mozilla.
- No public, supported Mozilla developer API or third-party client agreement for this use case was established in this research pass.

**Decision:** NO-GO for implementing Mozilla-specific private authentication, entitlement, Guardian, ProxyPass, or first-party identity emulation. GO for provider-neutral Rust core scaffolding, mock-provider tests, Windows networking research, and LAN Gateway design. Revisit Mozilla integration only with documented authorization or an officially supported client API.

## 2. User and deployment requirements

Primary target:
- Windows 10 laptop; model previously identified as Dell Vostro 1520.
- Upstream connectivity: laptop Wi-Fi.
- Downstream: laptop Ethernet connected to Archer C60 V3 WAN.
- Router distributes connectivity to Android and other LAN/Wi-Fi clients.
- User-requested normal-internet fallback when VPN becomes unavailable.
- VPN-only / fail-closed mode must remain available as a safer alternative.
- Low CPU and RAM overhead is important.

Hardware facts still required from the actual machine:
- Exact CPU model and supported instruction sets.
- Windows architecture and build.
- Installed RAM.
- Ethernet and Wi-Fi adapter models/drivers.
- Whether Windows ICS can share the intended interface combination without disrupting the existing Arman connection.

No assumptions about the exact Vostro 1520 CPU, Windows bitness, or adapter driver are accepted until measured.

## 3. Mozilla product and service distinction

Mozilla's current public Firefox Help documentation states:
- Firefox built-in VPN routes Firefox browser traffic through a secure proxy.
- It is not a full-device VPN.
- It has a 50 GB monthly data limit.
- Availability is staged and region/account dependent.
- Mozilla VPN is a separate product that protects the whole device.

Sources:
- https://support.mozilla.org/en-US/kb/built-in-vpn
- https://www.mozilla.org/products/vpn/

The presence of a Mozilla Account alone does not establish eligibility for every Mozilla VPN product or authorize arbitrary third-party clients.

## 4. Arman source review

Reviewed public source material:
- https://github.com/armanlife/arman-vpn-client
- https://github.com/armanlife/arman-vpn-client/blob/main/docs/OPENWRT.md
- https://github.com/armanlife/arman-vpn-client/blob/main/core/doc/AUTHENTICATION.md
- https://github.com/armanlife/arman-vpn-client/blob/main/core/doc/DEVELOPMENT.md
- https://github.com/armanlife/arman-vpn-client/blob/main/core/README.md

Findings:
1. Arman describes itself as unofficial and not affiliated with, sponsored, or endorsed by Mozilla.
2. The documented data path is SOCKS5 CONNECT / UDP ASSOCIATE through HTTP/2 or HTTP/3 proxy transports to Fastly.
3. Its core uses Go, quic-go, uTLS, sing-tun, gVisor, and other dependencies.
4. Its Windows TUN implementation uses a privileged service separated from the unprivileged core, with a named-pipe protocol.
5. Its authentication documentation describes Firefox Account session handling, OAuth tokens, Guardian ProxyPass, quota/status/activation requests, and first-party Firefox identity details.
6. The authentication document says a Firefox Account password can be stored for re-sign-in using AES-256-GCM with a key in the same data folder. Hutara will not adopt this design. Hutara will not persist the account password.
7. The same document describes registering a device record named "Firefox's built-in VPN". Hutara will not imitate a first-party Firefox device identity.
8. The OpenWrt guide specifies at least 128 MB RAM, 20 MB free storage, and supported CPU families x86_64, aarch64, or ARM32 Cortex-A5 and above. It explicitly excludes other CPU families. This is relevant to the user's Archer C60 V3: do not target Arman core on that router.
9. Arman's published repository is GPL-3.0. Hutara will not copy or adapt its code into a separately licensed implementation without a deliberate license-compliance review. Clean-room implementation and independent tests are preferred.

A technical description in a third-party repository is evidence of that repository's behavior, not proof that Mozilla supports or authorizes the same integration for another client.

## 5. Provider integration decision

### Allowed to proceed
- Provider-neutral interface definitions.
- Mock provider for tests.
- Generic HTTP/2 / HTTP/3 transport experiments against test endpoints under our control.
- Generic SOCKS5 / HTTP proxy mechanics.
- Windows TUN and Gateway prototypes independent of Mozilla accounts.
- Publicly documented OAuth/OIDC integration if a provider officially supports it.

### Blocked pending authorization
- Reusing Firefox's private client identity or scopes.
- Replaying undocumented first-party sign-in flows.
- Calling private Guardian entitlement/activation endpoints as an independent client.
- Registering the app as "Firefox's built-in VPN".
- Circumventing region, quota, entitlement, or account restrictions.
- Using account credentials or refresh tokens through an undocumented third-party flow.

A Firefox Account login screen is not sufficient authorization for downstream service APIs.

## 6. Windows and Gateway feasibility

The requested topology is feasible in principle:

    Upstream Wi-Fi -> Windows host -> Provider transport / TUN -> Internet
                                      |
                                      +-> LAN forwarding / NAT
                                             -> Ethernet
                                             -> Archer C60 V3 WAN
                                             -> downstream Wi-Fi clients

However, ICS does not automatically prove that forwarded LAN traffic follows the same route as the host's TUN traffic. The implementation must verify the actual packet path.

Backend decision remains open:
- First evaluate Windows ICS as the lowest-complexity NAT backend.
- Test whether ICS can share the TUN adapter or whether an explicit routing/forwarding design is required.
- Do not assume that sharing the physical Wi-Fi adapter will automatically forward downstream packets through TUN.
- If ICS cannot meet routing and failover requirements, evaluate Windows Filtering Platform (WFP) and supported Windows NAT/forwarding interfaces before considering a custom packet-forwarding engine.

Fail-open is explicitly requested, but it is a privacy downgrade: when the VPN fails, LAN traffic will leave over the normal ISP path. It must be opt-in, visibly indicated, and tested. VPN-only mode must be available.

## 7. Hardware and performance feasibility

The Vostro 1520 model name is known, but exact CPU/RAM/OS data is not. No target triple or CPU optimization flags should be finalized yet.

Required read-only evidence from the laptop:

    Get-CimInstance Win32_Processor |
      Select-Object Name, AddressWidth, NumberOfCores, NumberOfLogicalProcessors

    Get-CimInstance Win32_ComputerSystem |
      Select-Object TotalPhysicalMemory

    Get-CimInstance Win32_OperatingSystem |
      Select-Object Caption, OSArchitecture, Version, BuildNumber

    Get-NetAdapter |
      Format-Table Name, InterfaceDescription, Status, InterfaceIndex -AutoSize

Rust is appropriate for the low-resource Core, but it does not guarantee higher VPN throughput. Provider latency, encryption, transport, packet processing, and CPU capabilities dominate. Benchmark before setting hard performance budgets.

Wintun is a candidate, not yet an approved dependency. Confirm upstream support, architecture, driver signing, Windows version compatibility, license/redistribution terms, and exact artifact provenance before adoption.

## 8. Initial technology decisions

| Area | Decision | Status |
|---|---|---|
| Core language | Rust | Accepted |
| Architecture | Modular monolith | Accepted |
| Async runtime | Tokio | Candidate |
| Windows API | windows-rs | Candidate |
| TUN | Wintun | Pending compatibility/license review |
| IPC | Named Pipes with strict ACL | Accepted direction |
| Secret storage | Windows DPAPI | Accepted |
| Password persistence | Prohibited | Accepted |
| UI | Lightweight tray/CLI, later | Deferred |
| Gateway backend | ICS first, WFP/native alternative if required | Pending lab proof |
| Provider | Adapter abstraction + mock | Accepted |
| Mozilla private API | No implementation absent authorization | NO-GO |

## 9. Open blockers

| ID | Blocker | Required action | Exit evidence |
|---|---|---|---|
| B-01 | No documented Mozilla third-party client API/authorization established | Obtain official documentation or written authorization | URL/document and legal review |
| B-02 | Actual laptop CPU/RAM/Windows architecture unknown | Supply read-only PowerShell output | Hardware inventory |
| B-03 | ICS route behavior with TUN not proven | Isolated Windows lab test | Packet captures + IP/DNS results |
| B-04 | Wintun compatibility and redistribution review incomplete | Review upstream documentation/license | Dependency ADR |
| B-05 | Router topology and subnet conflicts not inventoried | Read-only router/LAN information | Network diagram with CIDRs |

## 10. Phase 0 gate

**Phase 0 status: BLOCKED for Mozilla-specific implementation; PARTIAL PASS for project architecture.**

Proceed next with:
1. Obtain actual hardware inventory.
2. Review Windows ICS/WFP options in an isolated test plan.
3. Establish a documented, authorized provider integration path.
4. Complete dependency/license review.
5. Only then approve Phase 1 implementation.

No runtime binaries, drivers, network settings, or credentials were changed by this Phase 0 work.
