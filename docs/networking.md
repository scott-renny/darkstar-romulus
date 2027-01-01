# ROMULUS network design

## Intended topology

A dedicated libvirt virtual network and bridge connect approved guests. The bridge has no host IPv4 or IPv6 address. No NAT, DHCP, gateway or configured forwarding is provided. Guests may communicate with other approved guests on the same isolated network.

## Enforcement

Containment is implemented in separately owned nftables bridge and IP-layer tables. The bridge rules address host input/output at the virtual bridge boundary. IP-layer rules provide additional host-boundary and cross-network forwarding denial. Existing firewall managers and production rules are not globally flushed or replaced.

## Validation evidence

- Actual guest-to-guest IPv4 connectivity passed.
- Actual guest-to-host synthetic boundary probes received no replies; bridge input drop counters increased.
- Actual guest-to-guest IPv6 connectivity passed.
- Actual guest-to-host IPv6 synthetic boundary probes received no replies; the relevant bridge input counters increased.
- Actual host-to-guest IPv6 test showed no replies and an IP-layer output counter increase; bridge output counter did not increase.
- Independent network namespaces demonstrated positive IPv4/IPv6 routing before policy and blocked inbound/outbound forwarding after policy; both directional deny counters were exercised.

These are scoped test results. Counter deltas may include background traffic, and namespace simulations are not equivalent to routing through a production network.

## Restrictions

Do not attach an external interface, add a bridge to a production or household LAN, enable NAT/forwarding, add a gateway, or create an internet path. Do not use the default libvirt NAT network for ROMULUS guests. Any topology change requires a reviewed design, rollback, explicit approval and renewed validation.
