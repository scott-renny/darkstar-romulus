# ROMULUS commissioning and control validation

**Checkpoint:** 31 December 2026 local / 1 January 2027 UTC.  
**Status:** Restricted supervised-workload foundation acceptance passed. This is not unrestricted containment or recovery acceptance.

## Summary

The foundation assurance utility reported 17 passed, 0 failed. Two diskless disposable guests booted official Linux Mint live media. Host firewall comparisons matched at recorded checkpoints, and selected protected production service states remained unchanged. No production services were restarted during the scoped tests.

## Evidence ledger

| ID | Test | Result |
|---|---|---|
| R-01 | Host virtualization and resource discovery | Scoped pass; secure-guest support warning kept distinct from observed guest Secure Boot |
| R-02 | Media provenance and guest runtime confinement | Signed checksum and ISO hash verified; two disposable guests booted; non-root, AppArmor, NoNewPrivs, seccomp and guest Secure Boot observed |
| R-03 | Actual guest internal IPv4 | 3/3 replies; 0% loss; connected subnet only |
| R-04 | Actual guest-to-host synthetic boundary | 5 probes, no replies; bridge input/output counters later nonzero; exact probe attribution unavailable |
| R-05 | Host firewall regression | Ordered rule and non-rule comparisons passed at acceptance checkpoints |
| R-06 | Scoped policy restore | Temporary namespace load, repeat no-op and partial-policy rejection passed |
| R-07 | Startup authorization | Invalid guest rejected; compliant guest passed after hook compatibility correction |
| R-08 | Simulated IPv6 internal connectivity | 3/3 replies in isolated namespace |
| R-09 | Simulated IPv6 guest-to-host | No replies; bridge input counter increased |
| R-10 | Simulated IPv6 host-to-guest | No replies; IP-layer output counter increased; bridge output remained zero |
| R-11 | IPv6-test production regression | Firewall exact match; protected service and evidence checks passed |
| R-12 | Stopped-state assurance | 17/17 checks passed; guests stopped; firewall comparison exact |
| R-13 | Independent cross-network forwarding | Positive IPv4/IPv6 routing before policy; four directional probes blocked after policy; deny counters exercised |
| R-14 | Session startup and supervision | Unsupervised start denied; supervised start passed; guard stop automatically stopped guest |
| R-15 | Runtime restrictive policy drift | Guard detected changed policy and stopped enrolled guest; test rule removed; original policy restored |
| R-16 | Actual dual-stack guests | IPv6 3/3 each direction; connected routes only; no default route shown |
| R-17 | Live IPv6 synthetic boundary | Three requests captured, no replies; bridge input counter increased; no capture kernel drops |
| R-18 | Unexpected live interface | Extra same-network interface detected; both enrolled guests stopped; persistent definitions unchanged |
| R-19 | Final assurance and regression | 17/17 stopped-state checks; no guests running; guard inactive; selected services and firewall matched |

## Engineering lessons and corrections

1. A stopped libvirt daemon does not mean all virtual networks are stopped. An existing default NAT network was preserved; its autostart was disabled. ROMULUS uses a dedicated network.
2. Runtime libvirt rule creation can change firewall object ordering. Baselines were captured after runtime settled; comparisons distinguish policy rules from handles/counters.
3. The standard nftables service had a global ruleset flush in its stop behavior. It was not enabled; ROMULUS restores only its own scoped tables.
4. The first hook rejected invalid startup correctly but also denied a compliant guest because it could not execute a custom helper. The hook was simplified to inspect canonical rule text directly; no broad AppArmor or permission changes were made.
5. The initial IPv6 host-to-guest assertion used the wrong firewall layer. Retesting both bridge and IP-layer counters identified the IP-layer output drop.
6. Runtime policy drift and unexpected interface tests were performed on disposable guests; no production firewall policy was changed.

## Current acceptance

**Accepted:** restricted supervised trusted workloads, subject to fresh per-session checks and approval.

**Not accepted / still open:**
- Complete live policy removal while guests run.
- Host reboot and cold-start restoration.
- Independent backup restoration.
- Windows guest provisioning and DC-11 acceptance.
- Broader hostile/adversary workload authorization.

Actual dual-stack internal guest communication, selected host-boundary tests, independent namespace forwarding denial, supervised startup, runtime restrictive policy drift response and unexpected interface response were tested. This does not prove resistance to privileged host compromise or all hypervisor escape paths.

## Evidence handling

Raw host evidence remains in access-restricted local checkpoint directories with integrity manifests. This repository contains sanitized summaries only. Do not publish host-specific identifiers, local paths, addresses, MACs, UUIDs, raw firewall exports, packet captures, credentials or keys.
