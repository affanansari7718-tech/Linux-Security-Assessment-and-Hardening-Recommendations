# Linux Security Assessment & Hardening Recommendations

## 1. Executive Summary

A security assessment was conducted on an Ubuntu 24.04.2 LTS virtual machine hosted in a controlled VMware lab environment.

The assessment examined user accounts and permissions, running services, network exposure, SSH availability, firewall configuration, security logging, auditing capabilities, and potential privilege escalation risks.

The assessment identified several opportunities to strengthen the system's security posture, particularly in host-based firewall protection, network service exposure, service isolation, security auditing, and log management.

No successful exploitation, system compromise, or confirmed privilege escalation path was established during the assessment.

A prioritized set of 12 hardening recommendations was developed, together with implementation considerations, verification procedures, and rollback planning.

**The assessed Ubuntu system was intentionally left unchanged. No remediation changes or post-remediation validation were performed.**

## 2. Assessment Details

| Item | Details |
|---|---|
| Project | Linux Security Assessment & Hardening Recommendations |
| Target Operating System | Ubuntu 24.04.2 LTS |
| Assessment Platform | VMware Workstation Pro |
| Assessment Machine | Kali Linux |
| Network Security Appliance | pfSense 2.8.1 |
| Assessment Type | Linux Security Assessment |
| Assessment Environment | Controlled Virtual Lab |
| Remediation Status | Recommendations prepared; not implemented |

## 3. Assessment Scope

The assessment was divided into the following phases:

1. User Accounts, Groups & Permissions
2. Processes, Services & System Security
3. SSH Configuration & Security
4. Firewall & Network Security
5. Security Logs & Auditing
6. Privilege Escalation Risk Assessment
7. Security Hardening & Remediation
8. Final Validation & Reporting

The assessment followed an evidence-based approach:

**Assess → Validate → Record → Recommend**

Observations were evaluated in context to distinguish confirmed weaknesses, potential risks, hardening opportunities, informational observations, and expected configurations.

## 4. Key Assessment Observations

### 4.1 User Accounts and Permissions

The ubuntu account had unrestricted sudo privileges consistent with its administrative role. Important authentication files had appropriately restricted permissions.

No unexpected account configurations or empty passwords were identified in the checks performed. No concerning world-writable permissions were identified in the reviewed /etc and /home/ubuntu locations.

The installed `pppd` executable had SUID-root permissions and was identified as package-managed.

### 4.2 Processes and Services

Several network-facing services were active, including:

- Nginx
- Samba
- BIND
- SNMP
- Avahi

The assessment identified opportunities to reduce unnecessary service exposure and strengthen systemd service isolation.

Samba guest-related configuration was present, but anonymous access to the reviewed share was not established.

### 4.3 SSH Security

The OpenSSH client was installed, but the OpenSSH server package was absent.

No active inbound SSH service was available for configuration assessment.

### 4.4 Firewall and Network Security

The Ubuntu host had no active UFW filtering rules, an empty nftables ruleset, and ACCEPT policies for the reviewed iptables chains.

Network scanning identified services accessible over IPv4 and IPv6, including Nginx and Samba over IPv6 link-local addressing.

The pfSense LAN configuration permitted broad LAN traffic. Same-subnet traffic between lab systems generally bypassed pfSense routing and filtering.

Host-based firewall protection and IPv6 filtering were identified as important hardening opportunities.

### 4.5 Security Logs and Auditing

The system had active journald and rsyslog services with persistent journal storage.

However, auditd and auditctl were absent, so the system did not have the dedicated userspace audit daemon or the associated audit-rule management utility available.

Wazuh Agent was installed and running, but successful manager communication and event delivery were not verified.

A previous boot journal warning indicated an unclean shutdown or journal recovery condition. It did not independently establish malicious tampering or compromise.

### 4.6 Privilege Escalation Assessment

The assessment reviewed:

- SUID and SGID executables.
- Linux capabilities.
- Scheduled tasks and systemd timers.
- Selected service execution paths.
- PATH configurations and directory permissions.
- Package integrity for selected privileged executables.

No confirmed privilege escalation path was established through the checks performed.

## 5. Hardening Recommendations Summary

Twelve recommendations were developed and prioritized.

| Priority | Recommendation | ID |
|---|---|---|
| P1 | Implement host-based firewall protection | P7-01 |
| P1 | Strengthen SNMP security | P7-02 |
| P1 | Reduce unnecessary network service exposure | P7-03 |
| P2 | Improve systemd service isolation | P7-04 |
| P2 | Implement dedicated security auditing | P7-05 |
| P2 | Review account and privilege management | P7-06 |
| P2 | Improve log retention and recovery | P7-07 |
| P2 | Review privileged binaries and capabilities | P7-08 |
| P3 | Secure SSH if introduced in the future | P7-09 |
| P3 | Investigate journal recovery warnings | P7-10 |
| P3 | Verify Wazuh agent-manager communication | P7-11 |
| P3 | Conduct a further kernel security review | P7-12 |

The detailed rationale, implementation considerations, verification procedures, and rollback planning are documented separately in `hardening-recommendations.md`.

## 6. Remediation Planning

A remediation plan was developed to support controlled implementation of the recommendations.

The plan considers:

- Prioritization based on security impact and exposure.
- Operational requirements and service dependencies.
- Configuration backups before changes.
- Suitable maintenance windows.
- Verification of configuration and service functionality.
- Security validation after implementation.
- Rollback procedures if changes cause unexpected issues.

No changes were applied to the assessed Ubuntu system.

## 7. Assessment Limitations

The following limitations apply:

- The assessment was conducted in a controlled virtual lab.
- Not every installed service or configuration was subjected to exploitation testing.
- No comprehensive kernel exploitation or privilege escalation testing was performed.
- Wazuh manager connectivity and event delivery were not verified.
- Some service security settings require further validation.
- The assessment did not include production environment testing.
- No remediation implementation or post-remediation retesting was performed.

The absence of a confirmed vulnerability during the assessment does not establish that the system is free from vulnerabilities.

## 8. Final Assessment Conclusion

The project provided a structured review of the Ubuntu system's security posture across access controls, system services, network exposure, firewall protection, security logging, auditing, and privilege escalation risks.

The assessment identified several areas where security controls could be strengthened and produced a prioritized set of hardening recommendations supported by the observations collected.

No successful exploitation, system compromise, or confirmed privilege escalation path was established through the assessment activities.

The project concluded with completed assessment documentation, risk classification, and remediation planning.

The assessed Ubuntu virtual machine was intentionally preserved in its original state. Hands-on implementation of the recommended security improvements is reserved for a separate hardening exercise.

---

**Project Status:** Assessment and remediation planning completed.

**Remediation Status:** Not implemented.

**Post-Remediation Validation:** Not performed.