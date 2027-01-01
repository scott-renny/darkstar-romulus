# ROMULUS security model and boundaries

## Assets to protect

- Operational host availability and integrity.
- Existing production services, firewall policy and monitoring.
- Host credentials, personal data and production configuration.
- Guest images, test identities, evidence and lab configuration.
- Isolation policy and authorization mechanisms.

## Trust boundaries

The physical host and hypervisor are trusted computing base components. Guests are less trusted, but the current acceptance scope is limited to approved trusted disposable workloads. The guest network is a separate logical network, not a physically separate machine or network appliance. The host remains a shared operational workstation.

## Security controls

- Dedicated lab-owned firewall tables; do not flush or replace unrelated firewall policy.
- No host bridge address, NAT, DHCP, default gateway or configured forwarding.
- Explicit guest identity and single-network attachment validation.
- Libvirt startup gate requiring valid policy and active supervision.
- Session-only periodic runtime verification.
- Automatic force-stop limited to enrolled disposable guests.
- Root-owned configuration and integrity manifests.
- Read-only stopped-state assurance utility.
- Local console management; no new remote listeners or SSH exceptions.
- Guest and network autostart disabled.

## Threats not fully addressed

- Privileged host compromise or malicious host administrator.
- Hypervisor or kernel vulnerabilities.
- A hung or compromised runtime guard and delayed polling response.
- Loss of libvirt management availability.
- Complete live policy removal while guests run (not yet tested).
- Physical attacks or side-channel risks.
- Shared-resource exhaustion beyond configured limits.
- Guest data loss caused by emergency force-stop.
- Unverified cold-start and independent backup restoration.

## Operating rules

Only separately approved trusted workloads are currently permitted. No real malware, hostile images, unrestricted exploitation, production scanning, external bridge, production credentials or data, or public honeypots. Stop all guests before production firewall maintenance. Unexpected connectivity, policy mismatch, resource pressure or monitoring failure is a stop condition.

This is an engineering control set, not a certification or guarantee that escape is impossible.
