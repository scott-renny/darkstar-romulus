# ROMULUS validation strategy

Validation is layered. A passing test at one layer does not imply acceptance at another.

| Layer | Required validation | Current state |
|---|---|---|
| Host readiness | Virtualization support, resources, host health, existing services and firewall baseline | Initial checks passed; refresh before each new workload |
| Artifact provenance | Official source, checksum/signature verification, licensing | Linux live media verified; Windows evaluation licensing/provenance preflight remains |
| Guest confinement | Non-root process, AppArmor, capabilities, seccomp, Secure Boot where supported | Observed for initial disposable guests |
| Network topology | Bridge, addressing, routes, NAT, DHCP, gateway, autostart and attachment | Foundation checks passed; refresh for every guest |
| Internal connectivity | Approved guest-to-guest IPv4/IPv6 behavior | Passed for initial guests |
| Boundary enforcement | Guest-to-host and cross-network deny tests with packet/counter evidence | Scoped actual guest tests and independent namespace tests passed; full live policy removal remains open |
| Startup authorization | Invalid and valid definitions, guard state and policy state | Passed for tested definitions |
| Runtime supervision | Policy drift, guard loss and unexpected interface attachment | Tested; automatic stop observed |
| Production regression | Before/after firewall and protected service comparison | Exact matches at recorded checkpoints |
| Recovery | Policy restoration, cold start, independent backup restore | Partial policy restoration tested in namespace; other gates open |
| Workload acceptance | Per-OS licensing, resource, recovery and security checks | Windows and Kali workloads not yet provisioned/accepted |

## Evidence standard

Each test record should include objective, scope, authorization, preconditions, baseline, exact procedure, expected result, observed result, evidence reference, integrity verification, deviations, cleanup, production regression and residual risk.

Distinguish actual guest tests from simulated namespace tests. Distinguish no reply from proven packet drop unless the relevant enforcement counter or packet capture supports that conclusion. Preserve failures and corrections; do not silently rewrite an unsuccessful first attempt as a pass.
