# ROMULUS architecture

## Purpose

ROMULUS provides a reusable KVM/libvirt-based sandbox for trusted engineering workloads. It is designed to make change testing repeatable and observable while maintaining a defined boundary from operational services.

## Logical layers

1. **Physical host:** DARKSTAR-MAIN-01, an operational workstation. It is shared infrastructure, not a dedicated bare-metal hypervisor.
2. **Virtualization:** KVM/QEMU and libvirt with local management access.
3. **Policy layer:** lab-owned nftables tables, a dedicated virtual network, and a canonical expected-policy reference.
4. **Authorization layer:** libvirt startup hook verifies enrolled guest identity, expected network attachment, policy and active session supervision.
5. **Runtime layer:** session-only guard periodically checks policy and guest/network state and requests scoped emergency shutdown on detected deviations or loss of supervision.
6. **Workload layer:** approved disposable guests, initially Linux live-media validation guests. Future DC-11 Windows workloads require separate capacity, licensing, recovery and acceptance review.
7. **Evidence layer:** local restricted raw evidence and sanitized, integrity-checked public summaries.

## Network principles

- Dedicated isolated virtual network.
- No host IP address on the dedicated bridge.
- No configured NAT, DHCP, gateway or forwarding for the sandbox network.
- Guest-to-guest communication is permitted within the approved isolated network.
- Host-boundary and cross-network traffic is denied by lab-owned bridge and IP-layer policy.
- No default libvirt NAT network for ROMULUS workloads.
- Guest and network autostart disabled.

## Control relationships

The libvirt hook is a startup authorization gate, not a continuous monitor. The runtime guard is a session-only monitor, not a host-wide security agent. The policy restoration utility is scoped and idempotent when the approved policy is already present; partial or unexpected policy requires manual review. The stopped-state assurance utility is not a live guest isolation test.

## Capacity

Resource allocation is workload-specific. Observed memory snapshots during the original two disposable guest test are not capacity guarantees. Before Windows guests are introduced, record actual available RAM, CPU contention, storage capacity, evaluation licensing, host workload and recovery constraints. Do not assume a full concurrent SOC stack is viable.

## Dependencies and consumers

ROMULUS is an enabling platform. DC-11 may consume it after platform acceptance gates and a separate DC-11 preflight. ARES remains a separate future range and must not be treated as a dependency or automatically connected to ROMULUS.
