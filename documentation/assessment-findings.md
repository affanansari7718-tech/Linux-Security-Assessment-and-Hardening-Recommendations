# Linux Security Assessment – Findings

## 1. Overview

This document summarizes the observations identified during the Linux Security Assessment of the Ubuntu 24.04.2 LTS virtual machine.

The findings cover user account security, system services, network exposure, firewall configuration, security logging, auditing, and privilege escalation risks.

The observations are classified according to their security significance. A configuration or exposed service is not automatically considered a vulnerability without sufficient evidence.

## 2. Part 1 – User Accounts, Groups & Permissions

### Observations

- The system had only one UID 0 account: root.
- The ubuntu account belonged to the sudo group and had unrestricted administrative privileges through sudo.
- Password expiration settings did not enforce a regular expiration period for the assessed account.
- Important authentication files, including `/etc/shadow` and `/etc/gshadow`, had appropriately restricted permissions.
- No unexpected ACL configurations were identified.
- The user's SSH directory had restrictive permissions, and its `authorized_keys` file was empty.
- No unexpected world-writable files or directories were identified in the reviewed `/etc` and user home locations.
- Temporary directories had the expected sticky-bit protection.
- SUID and SGID executables were reviewed. The installed `pppd` binary had SUID-root permissions, but no associated running process or service was identified.
- No unexpected unlocked service accounts or empty passwords were identified.

### Security Implications

The reviewed account and permission configurations did not establish a confirmed vulnerability.

Password expiration policy and the presence of privileged executables represent areas worth reviewing according to operational requirements.

The unrestricted sudo permission assigned to the ubuntu account was consistent with its administrative role.

## 3. Part 2 – Processes, Services & System Security

### Observations

- Several network-facing services were active, including Nginx, Samba, BIND, SNMP, and Avahi.
- Nginx was listening on TCP port 80.
- Samba was exposing file-sharing services on TCP ports 139 and 445.
- BIND was providing DNS services on port 53.
- SNMP was listening on UDP port 161, with access restrictions configured for the assessment environment.
- Avahi was providing multicast DNS functionality.
- CUPS was listening on loopback rather than an externally accessible interface.
- Wazuh Agent processes and services were present.
- The systemd isolation settings reviewed for Nginx and Samba showed limited use of several service-hardening options.
- Samba configuration allowed guest-related functionality at the configuration level, but anonymous access to the reviewed share was not established.
- BIND had a custom `lab008.test` DNS zone. Its complete recursion and zone-transfer security posture was not established.
- An SNMPv3 user with authentication and privacy settings was configured.

### Security Implications

The number of exposed services increases the system's attack surface.

Service exposure should be limited to actual operational requirements. Additional systemd service isolation and a review of SNMP access controls would strengthen the system's security posture.

The observations did not establish successful exploitation of any service.

## 4. Part 3 – SSH Configuration & Security

### Observations

- The OpenSSH client package was installed.
- The OpenSSH server package was not installed.
- The `ssh.service` unit was absent.
- No inbound SSH server configuration was available for assessment.

### Security Implications

The absence of an SSH server reduced the target's inbound remote-access attack surface.

There was no active SSH server configuration to evaluate. SSH security should be reviewed if remote SSH access is introduced in the future.

## 5. Part 4 – Firewall & Network Security

### Observations

- UFW was inactive.
- The nftables ruleset was empty.
- The iptables INPUT, FORWARD, and OUTPUT policies were ACCEPT.
- The Ubuntu machine had IPv4 connectivity through its configured LAN interface and an IPv6 link-local address.
- Network scanning identified exposed services over IPv4 and IPv6.
- Nginx and Samba were accessible over IPv6 link-local addressing.
- SNMP was detected over IPv4, while the corresponding IPv6 UDP probe reported the port as closed.
- pfSense was configured as the target's default gateway.
- pfSense LAN rules permitted broad IPv4 and IPv6 LAN traffic.
- No NAT port-forwarding rules or floating rules were identified.
- The pfSense WAN interface operated behind VMware NAT.

### Security Implications

The absence of active host-based firewall filtering represents a hardening opportunity.

Services accessible from the local network may be reachable by other systems on the same virtual subnet. Same-subnet traffic generally does not traverse the pfSense routing and filtering path.

IPv6 exposure must also be considered when developing firewall policies. IPv4 firewall rules alone are not sufficient to establish IPv6 protection.

No unauthorized access or exploitation was established.

## 6. Part 5 – Security Logs & Auditing

### Observations

- systemd-journald was active.
- Persistent journal storage was present.
- Rsyslog was enabled and running.
- Authentication and system log files had generally appropriate ownership and permissions.
- Authentication logs contained routine system and administrative activity.
- Failed local graphical login records were identified.
- The failed login records did not establish SSH brute-force activity.
- Previous boot journal records contained an unclean-shutdown or journal-recovery warning.
- Log rotation was configured with weekly rotation and four old versions.
- The auditd package and auditctl utility were absent.
- Dedicated audit-rule management and userspace audit collection were therefore unavailable.
- Wazuh Agent was installed, enabled, and running, but manager connectivity and event delivery were not verified.

### Security Implications

The system had functioning system logging through journald and rsyslog.

However, dedicated Linux audit-rule collection was not available through auditd. Log retention, recovery, and monitoring coverage should be reviewed.

The journal warning requires investigation but does not independently establish malicious tampering or a system compromise.

The presence of Wazuh Agent does not prove that security events are successfully reaching a central manager.

## 7. Part 6 – Privilege Escalation Risk Assessment

### Observations

- The ubuntu account had unrestricted sudo privileges consistent with its administrative role.
- SUID and SGID executables were reviewed.
- The installed `pppd` binary had SUID-root permissions and was identified as package-managed.
- No package verification differences were reported for the reviewed packages.
- Linux capabilities were identified on several executables, including `snap-confine` and `gst-ptp-helper`.
- The reviewed privileged executables and their parent directories had root ownership and were not writable by ordinary users.
- Cron directories and selected scheduled-task scripts had appropriate ownership and permissions.
- Systemd timers were reviewed.
- Selected systemd service execution paths were checked for unexpected write permissions.
- User and systemd manager PATH configurations were reviewed.
- No unexpected writable PATH directories or current-directory entries were identified.

### Security Implications

The review identified privileged executables and capabilities that deserve ongoing maintenance and security review.

However, no confirmed privilege escalation path was established from the checks performed.

The assessment did not include exploitation of kernel vulnerabilities or exhaustive testing of every executable, service dependency, and privilege escalation technique.

## 8. Overall Assessment Summary

The assessment identified several areas where security posture could be improved:

- Host-based firewall protection.
- Network service exposure.
- SNMP access and configuration security.
- systemd service isolation.
- Dedicated security auditing.
- Log retention and recovery.
- Privileged executable and capability reviews.
- Centralized security monitoring validation.

The reviewed configurations did not establish a successful compromise, confirmed exploitation, or a verified privilege escalation path.

These observations form the basis for the hardening recommendations documented separately.

## 9. Assessment Limitations

- Findings reflect the system state observed during the assessment.
- Not every installed service or configuration was subjected to exploitation testing.
- Some network and service behaviours require additional validation.
- Wazuh manager communication was not verified.
- Kernel security and all possible privilege escalation vectors were not exhaustively assessed.
- No remediation changes or post-remediation retesting were performed.

## 10. Conclusion

The assessment provided a structured review of the Ubuntu system's security configuration and identified several opportunities to strengthen its security posture.

The findings were evaluated in context to avoid confusing normal system behaviour, potential risks, and hardening opportunities with confirmed vulnerabilities.

The next stage of the project focuses on documenting the commands used during the assessment and presenting the prioritized hardening recommendations.