# Windows Networking Research — Phase 0

**Date:** 2027-01-02  
**Scope:** Public Microsoft and upstream documentation review only. No local Windows configuration was inspected or modified.

## 1. Internet Connection Sharing (ICS)

Microsoft documents the ICS COM interfaces, including INetSharingManager and INetSharingConfiguration. The API can enumerate connections and enable or disable sharing. Administrative privileges are required for configuration changes.

Sources:
- https://learn.microsoft.com/en-us/windows/win32/api/netcon/nn-netcon-inetsharingconfiguration
- https://learn.microsoft.com/en-us/windows/win32/api/netcon/nf-netcon-inetsharingmanager-get_inetsharingconfigurationforinetconnection
- https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ics/about-internet-connection-sharing-and-internet-connection-firewall

Operational limitations documented by Microsoft:
- ICS configures private addressing, DHCPv4, DNS forwarding, and a default gateway for downstream clients.
- ICS address allocation and several configuration details are not freely customizable.
- Competing DHCP/DNS/gateway services or third-party internet-sharing products can interfere.
- The API can manage connection sharing but does not prove which Windows route will be used for forwarded packets when a TUN interface is active.

Decision:
- ICS remains the first candidate because it avoids writing a custom NAT implementation.
- Its route selection and interaction with a VPN TUN must be proven in an isolated Windows test environment.
- Do not enable ICS on the user's daily-use laptop as part of Phase 0.

## 2. Windows Filtering Platform (WFP)

Microsoft documents WFP as the Windows network filtering architecture. It supports IPv4 and IPv6, user-mode management APIs, filtering at multiple network layers, and callout drivers for specialized packet/stream inspection and modification.

Sources:
- https://learn.microsoft.com/en-us/windows/desktop/fwp/about-windows-filtering-platform
- https://learn.microsoft.com/en-us/windows/win32/fwp/windows-filtering-platform-architecture-overview
- https://learn.microsoft.com/en-us/windows-hardware/drivers/network/introduction-to-windows-filtering-platform-callout-drivers

Engineering implications:
- WFP can be used for policy enforcement and filtering without automatically implying a custom kernel driver.
- Advanced callout behavior requires a kernel-mode driver and Windows Driver Kit work.
- A custom WFP callout driver would materially increase development, signing, compatibility, and security-review cost.
- WFP is not a drop-in replacement for NAT or ICS; its exact role must be specified.

Decision:
- Prefer supported user-mode Windows APIs and existing NAT/ICS capabilities.
- Use WFP user-mode filters only if required for precise leak prevention or policy enforcement.
- Do not build a custom kernel-mode callout driver in the initial release unless testing demonstrates it is unavoidable.

## 3. Wintun

Upstream Wintun documentation states that it is a Layer-3 TUN driver for Windows 7, 8, 8.1, 10, and 11. The official distribution includes signed platform-specific DLLs for AMD64, x86, ARM64, and ARM32. The source repository is GPL-2.0; prebuilt binaries distributed from wintun.net have a more permissive license included with the archive.

Sources:
- https://github.com/WireGuard/wintun
- https://www.wintun.net/

Engineering implications:
- Wintun is a credible TUN candidate for Windows 10, including older x86 systems, but actual driver and application compatibility must be tested on the target laptop.
- Use the official signed distribution; do not rebuild or rename driver artifacts casually.
- Review the exact license packaged with the selected binary archive before redistribution.
- The app must verify Authenticode signature and SHA-256 before installation/loading.
- Driver installation and removal require elevated privileges and must be isolated from the unprivileged UI.

Decision:
- Keep Wintun as the leading candidate, pending actual hardware inventory and a disposable-machine test.
- Do not install it on the user's laptop during research.

## 4. Gateway implementation ranking

| Option | Initial assessment | Decision |
|---|---|---|
| ICS COM API | Lowest custom networking code; constrained routing/configuration | First lab candidate |
| Windows user-mode NAT / supported APIs | More control; API and OS-version compatibility require study | Second candidate |
| WFP user-mode policy filters | Useful for enforcement and leak prevention | Conditional |
| Custom WFP kernel callout | High engineering and signing burden | Avoid in v1 |
| User-space full NAT/forwarder | Complex TCP/UDP, ICMP, state and performance work | Avoid unless required |

## 5. Mandatory lab proof

Before enabling a Gateway on a real laptop, use a disposable Windows 10 VM or spare machine with:
- One upstream interface.
- One downstream Ethernet interface or virtual NIC.
- A mock VPN/TUN endpoint under project control.
- Packet capture on upstream, TUN, and downstream paths.
- IPv4, IPv6, DNS, TCP, and UDP tests.
- VPN interruption and recovery tests.
- Route and firewall snapshot/rollback.

Acceptance requires proving the egress path for forwarded LAN traffic. A successful host-side VPN test alone is insufficient.
