# Scope & Methodology

## 1. Assessment Scope

The assessment focused on evaluating the security posture of an Ubuntu 24.04.2 LTS virtual machine operating within a controlled VMware lab environment.

The assessment covered local system security, network exposure, access controls, logging capabilities, and potential privilege escalation risks.

### 1.1 In-Scope Components

- Ubuntu user accounts and group memberships.
- File and directory permissions.
- SUID and SGID executables.
- Linux capabilities.
- Running processes and system services.
- Network listening sockets and exposed services.
- SSH server availability and configuration.
- Host firewall configuration.
- Network connectivity and pfSense firewall rules relevant to the target.
- System logs and authentication records.
- Logging and auditing services.
- Scheduled tasks and systemd timers.
- Privileged execution paths and selected privilege escalation vectors.
- Security hardening opportunities and remediation planning.

### 1.2 Lab Infrastructure

The following systems supported the assessment:

| System | Role |
|---|---|
| Ubuntu 24.04.2 | Assessment target |
| Kali Linux | Security assessment machine |
| pfSense 2.8.1 | Network firewall and gateway |
| VMware Workstation Pro | Virtualization platform |

### 1.3 Out-of-Scope Activities

The following activities were not part of this assessment:

- Exploitation of vulnerabilities to obtain unauthorized access.
- Destructive testing or intentional system disruption.
- Password cracking or brute-force attacks.
- Comprehensive penetration testing of every installed service.
- Kernel exploitation.
- Actual remediation or configuration changes on the assessed Ubuntu machine.
- Full validation of external security monitoring infrastructure.
- Production environment testing.

## 2. Assessment Methodology

The assessment followed an evidence-based methodology:

**Assess → Validate → Record → Recommend**

Each observation was examined in context before being classified or used to support a security recommendation.

### 2.1 Assessment

System configurations, user privileges, processes, services, network exposure, firewall rules, and security logs were examined using appropriate Linux utilities and network assessment tools.

### 2.2 Validation

Relevant observations were investigated to establish whether they represented:

- Confirmed security weaknesses.
- Potential security risks requiring additional validation.
- Hardening opportunities.
- Normal or expected system configurations.
- Informational observations.

An exposed service or permissive configuration was not automatically treated as an exploitable vulnerability.

### 2.3 Evidence Collection

Evidence was collected through command outputs, configuration reviews, service information, network scans, and system logs.

Evidence was interpreted in context, with limitations recorded where the available information could not establish a definitive conclusion.

### 2.4 Risk Assessment

Identified observations were evaluated based on relevant factors, including:

- Potential impact.
- Likelihood of exploitation.
- Network exposure.
- Required privileges or access.
- Operational requirements.
- Existing security controls.

### 2.5 Recommendations

Recommendations were developed based on the assessment findings.

They included suggested security improvements, implementation considerations, verification procedures, and rollback planning.

No recommended changes were applied to the assessed target.

## 3. Assessment Phases

| Phase | Assessment Area |
|---|---|
| Part 1 | User Accounts, Groups & Permissions |
| Part 2 | Processes, Services & System Security |
| Part 3 | SSH Configuration & Security |
| Part 4 | Firewall & Network Security |
| Part 5 | Security Logs & Auditing |
| Part 6 | Privilege Escalation Risk Assessment |
| Part 7 | Security Hardening & Remediation |
| Part 8 | Final Validation & Reporting |

## 4. Evidence Classification

Assessment observations were interpreted using the following classifications:

| Classification | Meaning |
|---|---|
| Confirmed Weakness | A security weakness directly established by available evidence. |
| Potential Risk | An observation that may introduce risk but requires additional validation. |
| Hardening Opportunity | A configuration or control that could be improved to strengthen security. |
| Informational | An observation that provides useful context but does not independently establish a security issue. |
| Expected Configuration | A configuration consistent with the system's intended operation. |

## 5. Assessment Limitations

The findings reflect the observed state of the target during the assessment.

Some conclusions were limited by the absence of exploitation testing, incomplete visibility into external integrations, and the scope of the checks performed.

The assessment should therefore not be interpreted as proof that the system is free from vulnerabilities.

## 6. System Preservation

The assessed Ubuntu virtual machine was intentionally left unchanged.

This preserved the original system state and ensured that the assessment findings remained separate from future hands-on hardening activities.