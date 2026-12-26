# Processes and Services – Evidence

## 1. Running Services

**Command:**
```bash
systemctl list-units --type=service --state=running --no-pager
```

**Observation:**

The command returned 39 loaded service units in the running state.

Relevant services identified:

- `nginx.service` – Web server
- `smbd.service` – Samba file-sharing service
- `nmbd.service` – Samba NetBIOS name service
- `named.service` – BIND DNS server
- `snmpd.service` – SNMP service
- `avahi-daemon.service` – Multicast DNS service
- `wazuh-agent.service` – Wazuh security monitoring agent
- `rsyslog.service` – System logging service
- `systemd-journald.service` – System journal logging service

**Security observations:**

Several network-facing services were active simultaneously, including web, file-sharing, DNS, SNMP, and multicast DNS services.

The presence of an active service does not independently establish that it is vulnerable or reachable from an external network. Its listening interfaces, access restrictions, and configuration must also be considered.

---

## 2. Listening Network Sockets

**Command:**
```bash
sudo ss -tulnp
```

**Relevant observations from the output:**

| Service | Protocol / Port | Listening address |
|---|---|---|
| Nginx | TCP 80 | `0.0.0.0`, `[::]` |
| Samba | TCP 139, 445 | `0.0.0.0`, `[::]` |
| Samba NetBIOS | UDP 137, 138 | Wildcard and LAN addresses |
| BIND DNS | TCP/UDP 53 | LAN, loopback and IPv6 link-local |
| SNMP | UDP 161 | `192.168.1.101` |
| Avahi | UDP 5353 | Wildcard IPv4 and IPv6 |
| CUPS | TCP 631 | Loopback only |
| BIND RNDC | TCP 953 | Loopback only |

**Security observations:**

- Nginx listens on TCP port 80 across IPv4 and IPv6 wildcard addresses.
- Samba listens on TCP ports 139 and 445 across IPv4 and IPv6 wildcard addresses.
- Samba NetBIOS uses UDP ports 137 and 138.
- BIND listens on DNS port 53 through the LAN interface, loopback, and an IPv6 link-local address.
- SNMP is bound to the Ubuntu LAN address `192.168.1.101`.
- Avahi listens on UDP port 5353 across IPv4 and IPv6 wildcard addresses.
- CUPS and BIND RNDC were observed listening on loopback addresses only.

**Technical note:**

- `0.0.0.0` represents all IPv4 interfaces.
- `[::]` represents all IPv6 interfaces.
- `127.0.0.1` and `::1` represent IPv4 and IPv6 loopback addresses.

These socket bindings identify potential network exposure. They do not independently prove reachability from other systems or the internet; firewall rules and network topology must also be considered.

---

## 3. Nginx systemd Hardening

**Command:**
```bash
systemctl show nginx.service -p NoNewPrivileges -p PrivateTmp -p ProtectHome -p ProtectSystem
```

**Actual output:**
```text
PrivateTmp=no
ProtectHome=no
ProtectSystem=no
NoNewPrivileges=no
```

**Observation:**

All four reviewed systemd hardening properties were disabled for the Nginx service.

This indicates an opportunity to improve service isolation through systemd security settings, subject to application compatibility testing.

---

## 4. Samba systemd Hardening

**Command:**
```bash
systemctl show smbd.service -p NoNewPrivileges -p PrivateTmp -p ProtectHome -p ProtectSystem
```

**Actual output:**
```text
PrivateTmp=no
ProtectHome=no
ProtectSystem=no
NoNewPrivileges=no
```

**Observation:**

All four reviewed systemd hardening properties were also disabled for the Samba `smbd` service.

This indicates an opportunity to strengthen service isolation and reduce the potential impact of service compromise.

---

## 5. Overall Assessment

The service and socket review identified several active network-facing services, including Nginx, Samba, BIND, SNMP, and Avahi.

The listening socket review showed that multiple services were bound to wildcard or LAN interfaces, while some services were restricted to loopback addresses.

The systemd review identified that all four checked hardening properties were disabled for both Nginx and Samba.

**Relevant security improvement areas:**

1. Review unnecessary network-facing services and restrict exposure.
2. Apply appropriate firewall controls to network services.
3. Strengthen systemd service isolation for Nginx and Samba.
4. Review service-specific configurations and access restrictions.

**Assessment limitation:**

This evidence documents service states, socket bindings, and selected systemd properties. It does not establish successful exploitation, unauthorized access, or external reachability by itself.

No service configuration or systemd settings were modified during this assessment.

---

**Evidence category:** Processes and Services  
**Target:** Ubuntu 24.04.2 LTS  
**Assessment type:** Linux Security Assessment & Hardening Recommendations