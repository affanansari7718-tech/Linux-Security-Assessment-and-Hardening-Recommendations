# Linux Security Assessment & Hardening Recommendations

## Project Overview

A security assessment of an Ubuntu 24.04.2 LTS virtual machine in a controlled VMware lab environment.

The project evaluated the system's security posture across user accounts and permissions, running services, SSH availability, network exposure, firewall configuration, security logging, auditing, and potential privilege escalation risks.

The assessment followed an evidence-based approach to identify security weaknesses, distinguish confirmed issues from potential risks, and develop prioritized hardening recommendations.

**Assessment Status:** Completed  
**Remediation Status:** Recommendations prepared; not implemented  
**Post-Remediation Validation:** Not performed

## Objectives

- Assess Linux user accounts, groups, and file permissions.
- Examine running processes and network-facing services.
- Review SSH availability and security considerations.
- Evaluate host-based firewall configuration and network exposure.
- Examine system logging and auditing capabilities.
- Identify potential privilege escalation risks.
- Develop prioritized security hardening recommendations.
- Document findings, limitations, and remediation considerations.

## Lab Environment

| Component | Details |
|---|---|
| Target System | Ubuntu 24.04.2 LTS |
| Assessment Machine | Kali Linux |
| Virtualization Platform | VMware Workstation Pro |
| Network Security Appliance | pfSense 2.8.1 |
| Environment | Controlled Virtual Lab |

## Assessment Scope

The project was divided into eight phases:

1. User Accounts, Groups & Permissions
2. Processes, Services & System Security
3. SSH Configuration & Security
4. Firewall & Network Security
5. Security Logs & Auditing
6. Privilege Escalation Risk Assessment
7. Security Hardening & Remediation
8. Final Validation & Reporting

## Key Findings

The assessment identified several opportunities to improve the system's security posture:

- No active host-based UFW filtering policy or nftables ruleset was identified.
- Multiple network-facing services were accessible over IPv4 and IPv6.
- SNMPv1/v2c community-based access was configured alongside an SNMPv3 user.
- Nginx and Samba had opportunities for stronger systemd service isolation.
- Dedicated userspace audit tooling was absent.
- Log retention and recovery settings warranted further review.
- Wazuh Agent was running, but manager communication and event delivery were not verified.
- No confirmed privilege escalation path was established through the checks performed.

These observations were evaluated in the context of the controlled lab environment. They should not all be interpreted as confirmed vulnerabilities.

## Hardening Recommendations

Twelve recommendations were developed and assigned priorities:

- **P1 – High:** Host-based firewall protection, SNMP security, and reduction of unnecessary network service exposure.
- **P2 – Medium:** systemd service isolation, dedicated security auditing, account and privilege management, log retention, and privileged binary review.
- **P3 – Low:** Future SSH security, journal recovery investigation, Wazuh communication verification, and further kernel security review.

Detailed implementation considerations, verification procedures, and rollback guidance are provided in the hardening recommendations document.

## Documentation

The `documentation/` directory contains the project's reports and technical references:

| File | Description |
|---|---|
| `project-overview.md` | Project background, objectives, environment, and overview |
| `scope-and-methodology.md` | Assessment scope, methodology, and limitations |
| `assessment-findings.md` | Findings and observations from assessment Parts 1–6 |
| `commands-reference.md` | Selected commands used during the assessment |
| `final-assessment-report.md` | Consolidated assessment results and conclusion |
| `hardening-recommendations.md` | Detailed recommendations and remediation planning |

## Evidence

The `evidence/` directory is organized according to the assessment phases.

Evidence is intended to support relevant observations and findings. Only selected, useful evidence should be included rather than every command output collected during the assessment.

## Tools and Technologies

- Ubuntu Linux
- Kali Linux
- VMware Workstation Pro
- pfSense
- Nmap
- systemd
- UFW
- nftables
- iptables
- journald
- rsyslog
- Wazuh
- Linux auditing utilities
- SNMP
- Samba
- BIND
- Nginx

## Assessment Limitations

- Conducted in a controlled virtual lab rather than a production environment.
- Not every service or configuration underwent exploitation testing.
- No comprehensive kernel exploitation or privilege escalation testing was performed.
- Wazuh manager connectivity and event delivery were not verified.
- No remediation changes were implemented.
- No post-remediation validation was performed.

The absence of a confirmed vulnerability during the assessment does not establish that the system is free from vulnerabilities.

## Final Outcome

The project resulted in a structured Linux security assessment, documented observations, risk classification, and twelve prioritized hardening recommendations.

The assessed Ubuntu virtual machine was intentionally preserved in its original state. Practical implementation of the recommendations and subsequent validation are reserved for a separate hands-on hardening exercise.

---

**Project Type:** Linux Security Assessment  
**Target:** Ubuntu 24.04.2 LTS  
**Status:** Assessment and remediation planning completed