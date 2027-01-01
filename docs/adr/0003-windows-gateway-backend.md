# ADR-0003: Windows Gateway backend

- **Status:** Proposed
- **Date:** 2027-01-02

## Context

The laptop receives upstream internet over Wi-Fi and must forward downstream traffic over Ethernet to the Archer C60 V3 WAN port. The Windows host's VPN TUN and ICS/NAT route interaction is not yet proven.

## Decision

Evaluate Windows Internet Connection Sharing (ICS) first in an isolated lab because it minimizes custom NAT code. Do not assume that sharing the physical Wi-Fi adapter forwards downstream packets through the VPN TUN. Capture and verify the actual route.

If ICS cannot satisfy route selection, DNS, IPv6, and failover requirements, evaluate supported Windows Filtering Platform (WFP) and Windows NAT/forwarding interfaces before designing a custom packet-forwarding implementation.

## Required proof

- Host traffic and LAN-forwarded traffic use the expected egress.
- VPN-only mode blocks non-tunnel egress after tunnel failure.
- Fail-open changes egress only after health checks and is visibly indicated.
- DNS and IPv6 follow the selected mode.
- Cleanup restores only application-owned settings.
