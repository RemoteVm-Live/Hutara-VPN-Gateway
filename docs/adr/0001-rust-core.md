# ADR-0001: Rust Core and Modular Monolith

- **Status:** Accepted
- **Date:** 2027-01-02

## Context

The target is an older Windows laptop with limited CPU and memory. The Core handles long-running network I/O, packet forwarding, route coordination, and a privileged Windows service boundary.

## Decision

Use Rust for the Core. Start as a modular monolith with one service process and a separate lightweight UI/CLI. Use Tokio only where asynchronous I/O is beneficial. Do not create microservices or multiple helper daemons without measured need.

## Alternatives

- Go: simpler development and mature networking ecosystem, but garbage collection and runtime footprint are less aligned with the low-memory objective.
- C/C++: mature Windows networking support but higher memory-safety burden.
- Rust: stronger memory-safety properties and fine-grained resource control, with higher development complexity.

## Consequences

- Rust expertise and Windows API testing are required.
- Build targets and CPU features must be selected from actual hardware inventory.
- Performance claims require benchmarks on the target machine.
- No target-cpu=native artifacts for general distribution.
