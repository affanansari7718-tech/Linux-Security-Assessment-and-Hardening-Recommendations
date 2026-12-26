# Linux Security Assessment – Hardening Recommendations

## 1. Introduction

This document presents the security hardening recommendations developed during the Linux Security Assessment of the Ubuntu 24.04.2 LTS virtual machine.

The recommendations are based on observations from Parts 1–6 of the assessment and are intended to strengthen the system's security posture.

They are prioritized according to security impact, network exposure, operational requirements, and the potential consequences of leaving the identified conditions unchanged.

**Important:** These are proposed improvements only. No configuration changes were implemented on the assessed Ubuntu system.

## 2. Recommendation Priorities

| Priority | Description |
|---|---|
| P1 – High | Improvements addressing important security exposure or protection gaps that should receive early attention. |
| P2 – Medium | Important security improvements that should be addressed after higher-priority items. |
| P3 – Low | Additional improvements, future security considerations, or areas requiring further validation. |

These priorities represent remediation planning priorities, not confirmed vulnerability severity ratings.

## 3. Detailed Recommendations

### P7-01 – Implement Host-Based Firewall Protection

**Priority:** P1

**Observation:**

- UFW was inactive.
- The nftables ruleset was empty.
- The reviewed iptables INPUT, FORWARD, and OUTPUT policies were ACCEPT.
- Multiple network-facing services were accessible during the assessment.

**Security Risk:**

Without host-based filtering, network-accessible services may be reachable by other systems that can communicate with the Ubuntu host.

This increases the importance of controlling which systems can access individual services.

**Recommendation:**

- Implement a host-based firewall policy.
- Allow only required inbound services.
- Restrict administrative and service access to authorized source addresses.
- Apply appropriate policies for both IPv4 and IPv6.
- Preserve necessary outbound connectivity.
- Review firewall rules whenever services or network requirements change.

**Verification:**

- Inspect the active firewall ruleset.
- Confirm that required services remain accessible.
- Confirm that unauthorized inbound connections are blocked.
- Test IPv4 and IPv6 filtering independently.

**Implementation Precautions:**

Back up existing firewall configurations and establish recovery access before applying restrictive rules. Avoid locking out administrative access or interrupting required services.

### P7-02 – Strengthen SNMP Security

**Priority:** P1

**Observation:**

- SNMP was listening on UDP port 161.
- SNMPv1/v2c community-based access was configured with restrictions to the Kali assessment machine.
- An SNMPv3 user with authentication and privacy settings was configured.

**Security Risk:**

SNMP community-based access does not provide the same security protections as properly configured SNMPv3 authentication and privacy.

An exposed or improperly managed community string could allow unauthorized monitoring information access.

**Recommendation:**

- Prefer SNMPv3 with authentication and privacy protection.
- Disable SNMPv1/v2c if legacy compatibility is not required.
- If older SNMP versions are necessary, restrict access to explicitly authorized management systems.
- Review SNMP views and permitted OIDs.
- Rotate any community credentials that may have been exposed during assessment or documentation, and avoid including community strings in project documentation or public repositories.
- Restrict UDP port 161 through firewall rules.

**Verification:**

- Review the effective SNMP configuration.
- Confirm that only authorized management systems can communicate with the service.
- Validate SNMPv3 authentication and privacy.
- Confirm that unnecessary SNMP versions and access paths are disabled.

**Implementation Precautions:**

Verify monitoring dependencies before changing SNMP settings. Ensure authorized monitoring continues to function after modifications.

### P7-03 – Reduce Unnecessary Network Service Exposure

**Priority:** P1

**Observation:**

The assessment identified several network-facing services:

- Nginx on TCP port 80.
- Samba on TCP ports 139 and 445, and UDP ports 137 and 138.
- BIND on TCP and UDP port 53.
- SNMP on UDP port 161.
- Avahi multicast DNS on UDP port 5353.

Network scanning also identified service exposure over IPv6 link-local addressing, including Nginx, Samba, BIND, and Avahi.

**Security Risk:**

Every unnecessary network-facing service increases the system's attack surface.

Services that are not required by the system's intended role may introduce avoidable exposure.

**Recommendation:**

- Review the operational requirement for every network-facing service.
- Disable or remove unnecessary services.
- Restrict Samba access to authorized systems.
- Review BIND listening interfaces and DNS access policies.
- Restrict Avahi if multicast discovery is unnecessary.
- Limit Nginx access according to its intended purpose.
- Review IPv4 and IPv6 exposure separately.

**Verification:**

- Review active listening sockets.
- Perform authorized network scans after changes.
- Confirm that required services remain accessible.
- Confirm that unnecessary services are no longer exposed.

**Implementation Precautions:**

Do not disable services without understanding their dependencies. DNS, file sharing, monitoring, and application functionality may depend on the reviewed services.

### P7-04 – Improve systemd Service Isolation

**Priority:** P2

**Observation:**

The reviewed systemd isolation properties for Nginx and Samba showed limited use of several hardening options, including:

- NoNewPrivileges
- PrivateTmp
- ProtectHome
- ProtectSystem

**Security Risk:**

Services operating with fewer isolation restrictions may have greater access to system resources than their intended functions require.

If a service is compromised, stronger isolation may help limit the potential impact.

**Recommendation:**

Review and apply suitable systemd service-hardening options where compatible, including:

- NoNewPrivileges
- PrivateTmp
- ProtectSystem
- ProtectHome
- Restrictive capability settings
- Additional namespace and filesystem restrictions where appropriate

The final settings should be determined by the actual requirements of each service.

**Verification:**

- Inspect effective systemd service properties.
- Confirm that services start and operate correctly.
- Test required file access and network functionality.
- Review service logs for permission or operational errors.

**Implementation Precautions:**

Apply restrictions incrementally. Incorrect isolation settings can prevent services from accessing required files, directories, sockets, or system resources.

### P7-05 – Implement Dedicated Security Auditing

**Priority:** P2

**Observation:**

- Journald and rsyslog were active.
- The auditd package and auditctl utility were absent.
- Dedicated audit-rule management and userspace audit collection were unavailable.

**Security Risk:**

Traditional system logging provides useful operational and security information, but it does not replace dedicated Linux audit-rule collection.

The absence of a dedicated audit subsystem limits the ability to collect events associated with specifically configured audit rules.

**Recommendation:**

- Evaluate and deploy auditd if required by the system's security monitoring needs.
- Establish appropriate audit rules for important security events.
- Consider monitoring authentication changes, account modifications, privileged activity, and sensitive configuration access.
- Define audit log storage and retention requirements.
- Review audit records periodically.

**Verification:**

- Confirm that auditd is active.
- Inspect configured audit rules.
- Generate controlled test events.
- Confirm that expected events are recorded.
- Verify audit log storage and access permissions.

**Implementation Precautions:**

Avoid excessive audit rules that generate unnecessary event volumes. Consider storage, performance, and monitoring requirements before deployment.

### P7-06 – Review Account and Privilege Management

**Priority:** P2

**Observation:**

- The ubuntu account had unrestricted sudo privileges consistent with its administrative role.
- Password expiration settings did not enforce a regular expiration period.
- The reviewed account and group configuration did not establish unexpected privileged access.

**Security Risk:**

Administrative privileges should be assigned according to operational requirements.

Accounts that retain unnecessary privileges or are not periodically reviewed can increase the consequences of account compromise.

**Recommendation:**

- Periodically review sudo group membership.
- Follow the principle of least privilege for additional accounts.
- Review account lifecycle and inactive account handling.
- Establish password and authentication policies appropriate to the environment.
- Review privileged access whenever administrative responsibilities change.

**Verification:**

- Review account and group membership.
- Inspect sudo permissions.
- Confirm that administrative privileges match approved responsibilities.
- Review password and account expiration policies.

**Implementation Precautions:**

Do not remove administrative privileges from the only required administrator without establishing an alternative authorized recovery method.

### P7-07 – Improve Log Retention and Recovery

**Priority:** P2

**Observation:**

- Journald persistent storage was present.
- Rsyslog was active.
- Log rotation was configured weekly with four old versions.
- Previous boot records contained a journal recovery or unclean-shutdown warning.
- Explicit local journald retention limits were not established in the reviewed configuration.

**Security Risk:**

Insufficient log retention can reduce the availability of historical records during incident investigations.

Unclear storage limits and recovery procedures can also affect log availability.

**Recommendation:**

- Define suitable journal storage and retention limits.
- Review logrotate policies according to operational and investigation requirements.
- Monitor available storage.
- Protect important logs from unauthorized modification.
- Consider forwarding security logs to a centralized logging system.
- Establish log backup and recovery procedures.

**Verification:**

- Review effective journald configuration.
- Inspect logrotate policies.
- Verify that logs are retained according to defined requirements.
- Confirm that storage monitoring and recovery procedures work as intended.

**Implementation Precautions:**

Retention changes should account for available storage, log volume, and investigation requirements. Do not delete existing logs merely to apply a new retention policy.

### P7-08 – Review Privileged Binaries and Capabilities

**Priority:** P2

**Observation:**

- SUID and SGID executables were reviewed.
- The installed pppd binary had SUID-root permissions.
- Linux capabilities were identified on executables including snap-confine and gst-ptp-helper.
- The reviewed privileged executables had root ownership.
- Package verification reported no differences for the selected reviewed packages.

**Security Risk:**

Privileged executables and Linux capabilities provide access to sensitive system operations.

Unnecessary or improperly managed privileges can increase the potential impact of software vulnerabilities or configuration errors.

**Recommendation:**

- Periodically inventory SUID and SGID executables.
- Review assigned Linux capabilities.
- Confirm that privileged binaries are package-managed and maintained.
- Remove unnecessary privileges only after validating application requirements.
- Monitor changes to important privileged executables.

**Verification:**

- Recheck SUID and SGID inventories.
- Review file capabilities.
- Inspect executable ownership and permissions.
- Verify package integrity for relevant packages.
- Confirm that required applications continue functioning.

**Implementation Precautions:**

Do not blindly remove SUID bits or capabilities. Legitimate system components may depend on them.

### P7-09 – Secure SSH if Introduced in the Future

**Priority:** P3

**Observation:**

- OpenSSH client was installed.
- OpenSSH server was not installed.
- The ssh.service unit was absent.

**Security Risk:**

No active inbound SSH server was identified during the assessment.

However, introducing SSH in the future creates a remote-access service that requires appropriate security controls.

**Recommendation:**

If SSH server functionality is introduced:

- Use key-based authentication where appropriate.
- Disable unnecessary authentication methods.
- Restrict access to authorized users.
- Apply suitable network firewall restrictions.
- Review authentication and session logging.
- Keep the SSH server package updated.

**Verification:**

- Review the effective SSH server configuration.
- Test authorized authentication.
- Confirm unauthorized access attempts are rejected.
- Verify network access restrictions.

**Implementation Precautions:**

Do not install or enable SSH solely to implement this recommendation. It is a future security consideration, not an identified weakness in the current system.

### P7-10 – Investigate Journal Recovery Warnings

**Priority:** P3

**Observation:**

Previous boot journal records contained a warning indicating that the system journal was corrupted or had not been cleanly shut down, followed by journal recovery behaviour.

**Security Risk:**

Repeated journal recovery events may affect log reliability and availability.

However, the observed warning does not independently establish malicious log tampering or a system compromise.

**Recommendation:**

- Review system shutdown and restart history.
- Investigate repeated unclean shutdowns.
- Examine relevant kernel and system logs.
- Review VMware virtual machine shutdown behaviour.
- Monitor for recurring journal recovery warnings.

**Verification:**

- Review journal records after subsequent normal shutdowns and startups.
- Confirm that the journal remains accessible.
- Investigate whether similar warnings recur.

**Implementation Precautions:**

Preserve relevant logs before attempting repairs or cleanup. Avoid treating a single recovery warning as proof of malicious activity.

### P7-11 – Verify Wazuh Agent-Manager Communication

**Priority:** P3

**Observation:**

Wazuh Agent was installed, enabled, and running.

However, successful manager connectivity and security event delivery were not verified during this assessment.

**Security Risk:**

An installed and running agent does not necessarily mean that centralized security monitoring is functioning correctly.

If communication fails, expected security events may not reach the central monitoring system.

**Recommendation:**

- Verify the configured Wazuh manager address.
- Check agent connectivity and registration.
- Review agent logs for communication errors.
- Confirm that expected security events reach the manager.
- Validate monitoring coverage and event processing.

**Verification:**

- Inspect agent service status and logs.
- Confirm successful manager communication.
- Generate an appropriate controlled test event.
- Verify that the event appears in the central monitoring interface.

**Implementation Precautions:**

Perform these checks with access to the authorized Wazuh manager. Agent status alone should not be used as proof of successful monitoring.

### P7-12 – Conduct Further Kernel Security Review

**Priority:** P3

**Observation:**

The assessment concentrated on user permissions, services, network exposure, logging, capabilities, and selected privilege escalation paths.

It did not include a comprehensive kernel security configuration review or kernel exploitation testing.

**Security Risk:**

Kernel security settings and system-level protections form an important part of the Linux security posture.

Additional review may identify configuration improvements that were outside the scope of the completed assessment.

**Recommendation:**

Conduct a dedicated review of:

- Kernel version and security updates.
- Relevant kernel security parameters.
- Address Space Layout Randomization (ASLR).
- Kernel module loading restrictions.
- Relevant attack-surface reduction settings.
- Available kernel security features and their operational requirements.

**Verification:**

- Inspect kernel version and update status.
- Review relevant effective kernel parameters.
- Confirm that selected protections are enabled as intended.
- Validate compatibility with system services and applications.

**Implementation Precautions:**

Kernel configuration changes can affect system stability and hardware or application compatibility. Back up relevant settings and establish recovery procedures before making changes.

## 4. Recommended Implementation Sequence

The following sequence provides a practical order for a future hardening exercise.

| Phase | Recommendations | Focus |
|---|---|---|
| Phase 1 | P7-01, P7-02, P7-03 | Network exposure and access control |
| Phase 2 | P7-04, P7-06, P7-08 | Service isolation and privilege management |
| Phase 3 | P7-05, P7-07 | Auditing and log management |
| Phase 4 | P7-10, P7-11, P7-12 | Further validation and system security |
| Phase 5 | P7-09 | Future SSH security, if SSH is introduced |

The implementation sequence should be adjusted according to operational dependencies, maintenance requirements, and the actual system role.

## 5. General Remediation and Verification Procedure

For each recommendation, a controlled implementation process should be followed:

1. Review the finding and confirm that it remains applicable.
2. Identify the relevant configuration and service dependencies.
3. Back up existing configuration files.
4. Plan the change and establish a rollback procedure.
5. Implement the change during an appropriate maintenance window.
6. Verify the effective configuration.
7. Test required application and network functionality.
8. Perform relevant security validation.
9. Record the results and retain supporting evidence.

## 6. Conclusion

The twelve recommendations provide a structured approach to improving the Ubuntu system's security posture.

They address network exposure, SNMP security, service isolation, account privileges, auditing, log management, privileged executables, and additional system security considerations.

These recommendations were developed from the observations recorded during the assessment.

No changes were applied to the assessed Ubuntu virtual machine. Actual implementation and post-remediation validation are reserved for a separate hands-on hardening exercise.

**Remediation Status:** Recommendations prepared; not implemented.

**Post-Remediation Validation:** Not performed.