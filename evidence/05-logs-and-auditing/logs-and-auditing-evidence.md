# Logs and Auditing – Evidence

## 1. Overview

This document records evidence collected during the logs and auditing assessment of the Ubuntu 24.04.2 LTS target system.

The assessment examined:

- System logging services.
- Availability of the Linux Audit subsystem's userspace tools.
- Wazuh agent service status.
- Wazuh agent communication with its configured manager.

The purpose was to evaluate the availability of logging and monitoring components and identify any operational limitations.

---

## 2. System Logging Services

### Command

`systemctl is-active systemd-journald rsyslog`

### Output

```text
active
active
```

### Observation

Both `systemd-journald` and `rsyslog` are active on the target system.

### Security Implication

The system has its standard systemd journal and rsyslog logging services running.

However, service activity alone does not establish that all relevant events are being collected, retained for an adequate period, protected against tampering, or forwarded successfully to a central logging system.

---

## 3. Linux Audit Availability

### 3.1 Check auditd Package

**Command**

`dpkg -l auditd`

**Output**

```text
dpkg-query: no packages found matching auditd
```

**Observation**

The `auditd` package is not installed on the target system.

### 3.2 Check auditctl Availability

**Command**

`command -v auditctl`

**Output**

No output.

**Observation**

The `auditctl` executable was not found in the system's executable search path.

### Security Implication

The standard userspace Linux Audit daemon and its rule-management utility are unavailable in the current installation.

This limits the availability of conventional audit-rule configuration and userspace audit event management.

This does not establish that the Linux kernel lacks audit capabilities or that the system has no security logging. The previously observed journald and rsyslog services remain active.

---

## 4. Wazuh Agent Status

### 4.1 Check Service Activity

**Command**

`systemctl is-active wazuh-agent`

**Output**

```text
active
```

### 4.2 Inspect Service Status

**Command**

`sudo systemctl status wazuh-agent --no-pager`

**Selected Output**

```text
● wazuh-agent.service - Wazuh agent
     Loaded: loaded (/usr/lib/systemd/system/wazuh-agent.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-21 00:22:23 IST; 5 days ago
      Tasks: 28 (limit: 1170)
     Memory: 21.4M (peak: 379.7M swap: 13.2M swap peak: 13.2M)
        CPU: 4min 59.972s
     CGroup: /system.slice/wazuh-agent.service
             ├─1853 /var/ossec/bin/wazuh-execd
             ├─1862 /var/ossec/bin/wazuh-agentd
             ├─1997 /var/ossec/bin/wazuh-syscheckd
             ├─2008 /var/ossec/bin/wazuh-logcollector
             └─2073 /var/ossec/bin/wazuh-modulesd
```

**Observation**

The Wazuh agent service is:

- Installed and loaded.
- Enabled to start automatically.
- Active and running.
- Operating with its main agent processes present.

### Security Implication

The local Wazuh agent installation and service are operational at the process level.

However, an active service does not necessarily mean that the agent is successfully communicating with its manager or forwarding monitoring data.

Further evidence was therefore examined.

---

## 5. Wazuh Manager Communication

### 5.1 Inspect Wazuh Agent Logs

**Command**

`sudo tail -n 30 /var/ossec/logs/ossec.log`

**Selected Output**

```text
2026/12/26 22:57:04 wazuh-agentd: INFO: Trying to connect to server ([192.168.1.102]:1514/tcp).

2026/12/26 22:57:07 wazuh-agentd: ERROR: (1216): Unable to connect to '[192.168.1.102]:1514/tcp': 'Transport endpoint is not connected'.

2026/12/26 22:57:59 wazuh-agentd: INFO: Requesting a key from server: 192.168.1.102

2026/12/26 22:58:02 wazuh-agentd: ERROR: (1208): Unable to connect to enrollment service at '[192.168.1.102]:1515'

2026/12/26 22:58:12 wazuh-agentd: WARNING: (4101): Waiting for server reply (not started). Tried: '192.168.1.102'. Ensure that the manager version is 'v4.12.0' or higher.

2026/12/26 22:58:12 wazuh-agentd: WARNING: Unable to connect to any server.
```

**Observation**

The agent repeatedly attempts to contact its configured Wazuh manager at `192.168.1.102`.

The logs show:

- Failed connection attempts to TCP port 1514.
- Failed enrollment connection attempts to TCP port 1515.
- Repeated waiting-for-server-reply warnings.
- An explicit warning that the agent cannot connect to any configured server.

### 5.2 Test Wazuh Manager TCP Port

**Command**

`nc -vz -w 3 192.168.1.102 1514`

**Output**

```text
nc: connect to 192.168.1.102 port 1514 (tcp) timed out: Operation now in progress
```

**Observation**

A TCP connection to the configured manager on port 1514 was not established within the specified timeout.

### 5.3 Test Manager Host Reachability

**Command**

`ping -c 4 192.168.1.102`

**Selected Output**

```text
From 192.168.1.101 icmp_seq=3 Destination Host Unreachable
From 192.168.1.101 icmp_seq=4 Destination Host Unreachable

--- 192.168.1.102 ping statistics ---
4 packets transmitted, 0 received, +4 errors, 100% packet loss
```

**Observation**

The Ubuntu target (`192.168.1.101`) reported that the destination host was unreachable.

No ICMP echo replies were received from the configured manager address.

### Security Implication

The collected evidence confirms that the Wazuh agent cannot currently establish communication with its configured manager.

The unsuccessful host reachability and TCP connection tests are consistent with a network-level reachability problem. However, the precise cause has not been established.

Possible causes include manager availability, virtual network connectivity, incorrect addressing, or network filtering.

The evidence does not establish that the Wazuh manager is powered off or identify a specific network fault.

Consequently, successful centralized event reporting and monitoring from this agent could not be verified.

---

## 6. Consolidated Findings

| Assessment Area | Observation | Result |
|---|---|---|
| systemd-journald | Active | Available |
| rsyslog | Active | Available |
| auditd | Package not installed | Not available |
| auditctl | Executable not found | Not available |
| Wazuh agent | Enabled and running | Locally operational |
| Wazuh manager connection | TCP 1514 connection failed | Communication unsuccessful |
| Wazuh enrollment | TCP 1515 connection failed | Enrollment communication unsuccessful |
| Manager reachability | Destination Host Unreachable | Unsuccessful |

---

## 7. Assessment Conclusion

The target system has active system logging services through `systemd-journald` and `rsyslog`. However, the standard userspace Linux Audit daemon and `auditctl` utility are not installed.

The Wazuh agent is installed, enabled, and running locally, but its communication with the configured manager at `192.168.1.102` is unsuccessful.

The assessment therefore identified two notable areas for improvement:

1. Deploy and configure appropriate Linux Audit capabilities where required by the system's security monitoring objectives.
2. Investigate and restore reliable Wazuh agent-to-manager connectivity so that centralized monitoring can be verified.

No logging or monitoring remediation was performed during this assessment. The target system was left unchanged.

**Evidence limitation:** These checks establish the observed service states and communication failures at the time of assessment. They do not establish the completeness or integrity of all collected logs, nor do they identify the definitive root cause of the Wazuh connectivity failure.