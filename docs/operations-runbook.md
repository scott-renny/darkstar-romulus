# ROMULUS supervised operations runbook

This is the public operational sequence. Use the approved root-owned local utilities and guest definitions on the authorized host; do not paste private host details or secrets into public records.

## Before a session

- Confirm objective, approval, trusted media provenance and licensing.
- Ensure no production firewall maintenance is planned during the session.
- Confirm resource headroom and guest resource ceilings.
- Verify configuration integrity, canonical policy, startup hook and runtime guard.
- Review guest identity, network attachments, confinement and autostart settings.
- Use the scoped activation utility only when policy tables are both absent. If both exist, it verifies and does nothing. Partial or unexpected policy is a stop condition.
- Confirm the dedicated network has no host address, NAT, DHCP, gateway or unintended attachment.
- Run stopped-state assurance. A failed check is a hold, not a bypass.
- Start session-only supervision and verify it is active.
- Start only explicitly enrolled approved guests through libvirt.

## During a session

- Use synthetic identities, data and logs.
- Keep supervision active.
- Record expected and observed results.
- Do not connect to production, household or overlay networks.
- Do not attach external NICs, share host directories or use production credentials/data.
- Do not run real malware, unrestricted exploitation, production scanning or hostile workloads.
- Stop on policy mismatch, unexpected connectivity, resource pressure, monitoring failure, scope change or production maintenance requirement.

## Shutdown

1. Save sanitized results and unresolved issues.
2. Shut down guests; force-stop only approved disposable guests when required.
3. Verify no test guest remains running.
4. Stop session supervision.
5. Verify policy and capture post-session service and firewall state.
6. Compare policy rules and record deviations.
7. Stop the dedicated network only when no guests are attached and the change is approved.
8. Re-run stopped-state assurance and preserve local evidence integrity manifests.

## Stop conditions

If supervision fails, policy is partial or unexpected, guest attachment changes, unexpected connectivity occurs, or host management is unavailable, stop the exercise. Verify enrolled guests are stopped. Do not blindly flush or overwrite firewall rules.
