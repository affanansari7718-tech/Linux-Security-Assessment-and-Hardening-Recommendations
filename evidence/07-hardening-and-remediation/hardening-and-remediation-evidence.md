# Hardening and Remediation – Evidence

## 1. Overview

This document records the outcome of the hardening and remediation planning stage of the Linux Security Assessment.

The purpose of this stage was to consolidate the security gaps identified during Parts 1–6 and establish appropriate remediation recommendations.

**Important:** This was a recommendation-only stage. No hardening changes, configuration modifications, or remediation activities were performed on the assessed Ubuntu 24.04.2 LTS target.

## 2. Assessment Approach

The recommendations were derived from the evidence collected during the assessment.

The review covered:

- User accounts and permissions.
- Running processes and network services.
- SSH availability and security.
- Host firewall and network configuration.
- System logging and auditing.
- Privilege-escalation risks.

Each recommendation was assigned a priority to help organize future remediation activities.

## 3. Consolidated Remediation Recommendations

| ID | Recommendation | Priority |
|---|---|---|
| P7-01 | Implement host-based firewall protection | P1 – High |
| P7-02 | Strengthen SNMP security and rotate exposed credentials | P1 – High |
| P7-03 | Reduce unnecessary network service exposure | P1 – High |
| P7-04 | Improve systemd service isolation | P2 – Medium |
| P7-05 | Install and configure Linux Audit | P2 – Medium |
| P7-06 | Review account and privilege management | P2 – Medium |
| P7-07 | Review log retention and protection | P2 – Medium |
| P7-08 | Review privileged binaries and Linux capabilities | P2 – Medium |
| P7-09 | Secure SSH before enabling remote administration | P3 – Low |
| P7-10 | Investigate system journal warnings | P3 – Low |
| P7-11 | Restore Wazuh agent-to-manager communication | P3 – Low |
| P7-12 | Review kernel security and update status | P3 – Low |

Detailed descriptions, observations, risks, recommendations, and verification criteria are documented separately in:

`documentation/hardening-recommendations.md`

## 4. Recommended Remediation Phases

### Phase 1 – Reduce Network Exposure

- Implement host-based firewall protection.
- Strengthen SNMP security.
- Review unnecessary network-facing services.

### Phase 2 – Strengthen Host Security

- Improve systemd service isolation.
- Configure Linux Audit.
- Review account and privilege management.
- Improve log retention and protection.
- Review privileged binaries and capabilities.

### Phase 3 – Operational Security Improvements

- Secure SSH if remote administration is required.
- Investigate journal warnings.
- Restore Wazuh manager communication.
- Review kernel security and update status.

## 5. Future Validation Requirements

After remediation is performed on a separate test system, validation should include:

- Testing firewall rules and network accessibility.
- Confirming unnecessary services are disabled or restricted.
- Verifying SNMP authentication and access restrictions.
- Checking systemd isolation properties.
- Confirming audit events are collected.
- Reviewing account privileges and permissions.
- Testing log retention and protection.
- Rechecking SUID/SGID permissions and Linux capabilities.
- Validating Wazuh agent enrollment and event forwarding.
- Confirming kernel security updates.

## 6. Remediation Status

| Item | Status |
|---|---|
| Security assessment | Completed |
| Findings review | Completed |
| Hardening recommendations | Documented |
| Remediation implementation | Not performed |
| Post-remediation validation | Not performed |

The assessed Ubuntu system was intentionally left unchanged.

Future hands-on hardening and validation will be performed on a separate virtual machine.

## 7. Conclusion

The hardening and remediation stage consolidated the security gaps identified during the assessment into 12 prioritized recommendations.

These recommendations provide a structured plan for improving the system's security posture.

No remediation was implemented, and no post-remediation security claims are made.