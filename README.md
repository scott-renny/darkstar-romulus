# DARKSTAR ROMULUS

**Secure Virtualization, Isolation and Engineering Sandbox Platform**

ROMULUS is a reusable, security-controlled KVM/QEMU and libvirt platform hosted on the primary Linux engineering workstation. It supports trusted engineering experiments, infrastructure validation, troubleshooting, integration testing and recovery rehearsal.

ROMULUS is a platform project, not a cybersecurity curriculum or unrestricted adversary range. Its first planned consumer is **DC-11**, the original COC Phase 10 enterprise identity-security lab. **ARES** remains a separate, broader future cyber range.

## Status

**Restricted supervised-workload foundation acceptance passed — 1 January 2027.** The recorded stopped-state assurance reported 17/17 checks passed. Actual disposable guests were used to validate dual-stack internal connectivity, selected host-boundary behavior, supervised startup, runtime policy-drift response and unexpected same-network interface response. Independent namespace tests validated cross-network forwarding denial. Protected production service state and firewall comparisons matched at recorded checkpoints.

This is not unrestricted containment or disaster-recovery acceptance. Complete live policy removal, host cold-start/recovery and independent backup restoration remain unverified. Windows guest provisioning has not started. See [commissioning](docs/commissioning.md).

## Architecture

```mermaid
flowchart TD
 H["Primary Linux engineering workstation — shared operational host"]
 V["KVM / QEMU + libvirt"]
 C["Scoped nftables policy, startup gate, session runtime guard"]
 N["Dedicated isolated virtual network"]
 G1["Approved disposable guest"]
 G2["Approved disposable guest"]
 DC["DC-11 — separate consumer project"]
 A["ARES — future separate cyber range"]
 H --> V --> C --> N
 N --- G1
 N --- G2
 DC -. "planned consumer; not provisioned" .-> N
 A -. "separate future scope" .-> H
```

The hypervisor and guests share physical hardware with operational workloads. The network and host controls reduce exposure but do not provide physical isolation or protect against privileged host compromise.

## Responsibilities

- KVM/QEMU and libvirt platform design.
- Dedicated virtual networking and host-side containment.
- Guest identity, attachment and startup authorization.
- Session-only runtime supervision and scoped emergency response.
- Guest lifecycle, resource controls and operational runbooks.
- Policy integrity, validation, recovery design and evidence.

## Documentation

- [Architecture](docs/architecture.md)
- [Security model](docs/security-model.md)
- [Network design](docs/networking.md)
- [Runtime supervision](docs/runtime-supervision.md)
- [Commissioning and validation](docs/commissioning.md)
- [Operations runbook](docs/operations-runbook.md)
- [Recovery and open gates](docs/recovery.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Validation strategy](docs/validation.md)
- [Changelog](CHANGELOG.md)

## Project relationships

| Project | Responsibility |
|---|---|
| [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) | Program catalogue and cross-project index |
| **ROMULUS** | Reusable virtualization, isolation, runtime supervision and platform assurance |
| **DC-11** | Original COC Phase 10 enterprise identity-security lab; planned ROMULUS consumer |
| **ARES** | Future advanced multi-range cybersecurity environment |
| primary Linux engineering workstation | Host-specific implementation and restricted operational records |

## Operating boundary

Only approved trusted workloads are currently in scope. No hostile workloads, real malware, unrestricted exploitation, production scanning, external bridging, production credentials/data, internet-facing honeypots or unauthorized testing. Guests and network autostart remain disabled. Sessions require explicit policy verification and active runtime supervision. Stop guests before production firewall maintenance.

Public documentation excludes credentials, keys, private paths, host-specific addresses, MAC addresses, guest UUIDs, raw firewall exports, packet captures and sensitive operational identifiers. No formal NIST or CIS compliance certification is claimed.
