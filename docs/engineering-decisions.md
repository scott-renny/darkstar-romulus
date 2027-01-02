# ROMULUS engineering decisions

| Decision | Rationale | Consequence |
|---|---|---|
| ROMULUS is a standalone platform project | Reusable virtualization and containment are separate from any single lab | DC-11 and future consumers keep their own objectives and evidence |
| Use existing KVM/QEMU and libvirt | FOSS, available on Linux workstation and avoids another hypervisor stack | Shared-host risk must be explicit |
| Dedicated network, not default NAT | Default NAT creates an external path and weakens isolation | No internet updates during exercises; clean provisioning must be separately reviewed |
| No host bridge address or gateway | Minimize host and cross-network exposure | Local console remains the management path |
| Scoped nftables tables only | Avoid disturbing production firewall managers and policies | No global ruleset flush/reload |
| Startup gate plus session-only runtime guard | Deny unsupervised start and respond to tested drift | Not always-on or instantaneous; disposable workloads only |
| Guests/network do not autostart | Require explicit per-session review | More operator steps, fewer unattended workloads |
| Public evidence is sanitized summaries | Preserve useful engineering evidence without disclosing operational details | Raw evidence remains restricted locally |
| DC-11 is the first planned consumer | Preserve original COC Phase 10 identity lab while keeping ROMULUS platform-independent | DC-11 provisioning remains separately gated |
| ARES remains separate and future | Avoid turning ROMULUS into a full cyber range | No ARES dependency or premature integration |

## Change governance

Any change to host networking, firewall policy, libvirt hooks, runtime supervision, guest enrollment, resource allocation or recovery behavior requires a defined scope, baseline, rollback, test plan, approval and post-change regression. Preserve failed test evidence and document corrective action. Do not claim acceptance from a syntax check alone.
