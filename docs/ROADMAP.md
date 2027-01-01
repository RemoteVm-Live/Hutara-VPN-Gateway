# Engineering Roadmap

## Stage gates

| Phase | Scope | Current state | Exit gate |
|---|---|---|---|
| 0 | Feasibility, compatibility, threat model | Partial; provider blocked | Authorized provider path, hardware inventory, Windows Gateway proof plan |
| 1 | Rust workspace, CI, mock provider | Not started | Clean build, lint, unit tests, SBOM baseline |
| 2 | Provider authentication/session | Blocked on Phase 0 provider authorization | Documented supported auth, no password persistence |
| 3 | Transport and local proxy | Not started | Mock transport tests, bounded resources, no unauthorized provider calls |
| 4 | TUN and full tunnel | Not started | IPv4/IPv6/DNS acceptance tests |
| 5 | Windows Service and hardening | Not started | IPC, DPAPI, privilege and recovery tests |
| 6 | Ethernet LAN Gateway and failover | Not started | Real packet-path and leak tests in isolated lab |
| 7 | Tray UI, installer, signed release | Not started | Reproducible build, signed release, install/uninstall recovery |

## Work sequencing

1. Close Phase 0 blockers before provider-specific development.
2. Build provider-neutral types and mock tests only after the hardware/target baseline is known.
3. Do not install a driver or change routing/ICS on the user's daily-use laptop during early development.
4. Use a disposable Windows test environment for TUN, firewall, ICS, and failover tests.
5. Keep each phase in a separate branch and merge only after acceptance evidence is reviewed.

## Initial performance budgets

These are provisional targets, not promises:
- Idle service memory: <= 60 MiB.
- Idle CPU: <= 1% averaged over 5 minutes.
- Worker threads: 2-3 unless benchmarks justify more.
- No unbounded queues or packet buffers.
- Long-running memory stability test: 24 hours.

Revise budgets after the actual laptop baseline is measured.
