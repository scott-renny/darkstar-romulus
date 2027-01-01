# ROMULUS startup authorization and runtime supervision

## Startup gate

The libvirt QEMU hook rejects unapproved guest definitions and requires the expected ROMULUS policy, enrolled guest identity, expected network attachment and active runtime supervision. A deliberately invalid guest request was rejected. A compliant disposable guest started after a helper execution compatibility issue was corrected. The final hook and configuration integrity manifest were verified.

## Session-only guard

The systemd guard is static and is not enabled at boot. It is started explicitly for an approved session. Startup is denied when supervision is inactive. The guard periodically verifies the policy and enrolled guest/network state. On detected drift or loss of supervision, it requests force-stop of enrolled disposable guests only.

## Tested behavior

- Startup while guard inactive: rejected.
- Startup while guard active and policy valid: passed.
- Stopping supervision with an enrolled guest running: guest stopped.
- Adding an extra restrictive rule to a ROMULUS-owned chain: policy mismatch detected and enrolled guest stopped.
- Attaching an unexpected additional interface to the isolated ROMULUS network: unexpected interface count detected and both enrolled guests stopped.
- Original policy and persistent guest definitions were verified after tests.

## Limitations

Detection and response are periodic, not instantaneous. Force-stop can lose guest data. The guard does not protect against privileged host compromise, a hung watcher, unavailable hypervisor management, or every possible kernel/hypervisor failure. Complete live policy removal while guests are running remains untested. Do not represent this guard as always-on protection.
