# ROMULUS recovery and open acceptance gates

## Current recovery posture

A scoped on-demand policy restoration utility was tested in an isolated network namespace. It restores only ROMULUS-owned tables when both are absent, verifies and does nothing when policy is already valid, and rejects partial policy. This is not evidence of successful host reboot recovery or independent backup restoration.

## Open gates

1. **Complete live policy loss:** direct missing-policy behavior was tested in isolated namespaces; complete live removal while guests are running remains deliberately untested.
2. **Cold start:** schedule a controlled maintenance window to verify host reboot behavior, libvirt network state, policy restoration, hook behavior and service health.
3. **Independent backup restoration:** no independent backup restore has been validated. Define backup scope, location, integrity and recovery procedure before claiming recovery acceptance.
4. **Windows workload recovery:** before DC-11 provisioning, define clean rebuild, domain recovery and client rejoin procedures. Snapshots are not independent backups.
5. **Guest data-loss behavior:** runtime emergency force-stop may lose data. Current acceptance is for disposable guests only.

## Recovery principles

- Stop guests before policy repair or production firewall maintenance.
- Never flush the global ruleset to recover ROMULUS.
- Do not overwrite partial or unknown policy automatically.
- Restore only the dedicated lab-owned policy after reviewing the live ruleset.
- Reconcile the policy reference, hook, runtime guard and integrity manifest together.
- Re-run production regression and stopped-state assurance after approved changes.
