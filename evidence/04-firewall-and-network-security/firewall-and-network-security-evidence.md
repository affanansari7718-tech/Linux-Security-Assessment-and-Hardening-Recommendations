# Firewall and Network Security – Evidence

## 1. UFW Firewall Status

**Command:**
```bash
sudo ufw status verbose
```

**Actual output:**
```text
Status: inactive
```

**Observation:**

UFW is currently inactive and is not enforcing firewall rules on the Ubuntu host.

This indicates that UFW is not providing active host-based traffic filtering.

---

## 2. nftables Ruleset

**Command:**
```bash
sudo nft list ruleset
```

**Actual output:**

No output.

**Observation:**

The command returned no output, indicating that no nftables tables, chains, or rules were displayed in the current ruleset.

No nftables filtering rules were identified through this check.

---

## 3. IPv4 iptables Configuration

**Command:**
```bash
sudo iptables -S
```

**Actual output:**
```text
-P INPUT ACCEPT
-P FORWARD ACCEPT
-P OUTPUT ACCEPT
```

**Observation:**

All three iptables chains use the `ACCEPT` default policy.

| Chain | Default policy | Security implication |
|---|---|---|
| INPUT | ACCEPT | Incoming packets are accepted by default. |
| FORWARD | ACCEPT | Forwarded packets are accepted by default. |
| OUTPUT | ACCEPT | Outgoing packets are accepted by default. |

No additional rules were displayed.

This indicates that iptables is not applying restrictive filtering through the displayed ruleset.

---

## 4. IPv6 iptables Configuration

**Command:**
```bash
sudo ip6tables -S
```

**Actual output:**
```text
-P INPUT ACCEPT
-P FORWARD ACCEPT
-P OUTPUT ACCEPT
```

**Observation:**

All three IPv6 iptables chains use the `ACCEPT` default policy.

| Chain | Default policy | Security implication |
|---|---|---|
| INPUT | ACCEPT | Incoming IPv6 packets are accepted by default. |
| FORWARD | ACCEPT | Forwarded IPv6 packets are accepted by default. |
| OUTPUT | ACCEPT | Outgoing IPv6 packets are accepted by default. |

No additional rules were displayed.

This indicates that the displayed IPv6 iptables configuration does not provide restrictive packet filtering.

---

## 5. Network Interface Configuration

**Command:**
```bash
ip -br addr
```

**Actual output:**
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens33            UP             192.168.1.101/24 fe80::20c:29ff:fe6d:b920/64
```

**Observation:**

The Ubuntu system has two network interfaces listed:

| Interface | Status | Address | Purpose |
|---|---|---|---|
| `lo` | UNKNOWN | `127.0.0.1/8`, `::1/128` | Local loopback |
| `ens33` | UP | `192.168.1.101/24` | Primary LAN interface |
| `ens33` | UP | `fe80::20c:29ff:fe6d:b920/64` | IPv6 link-local address |

The primary network interface is active and has both IPv4 and IPv6 addressing.

---

## 6. Lab Network Context

The assessment was conducted within a controlled VMware virtual network.

Relevant network components:

| System | IPv4 address | Role |
|---|---|---|
| Ubuntu | `192.168.1.101` | Assessment target |
| Kali Linux | `192.168.1.104` | Assessment machine |
| pfSense | `192.168.1.1` | LAN gateway and firewall |

**Network observation:**

Ubuntu and Kali operate within the same LAN subnet (`192.168.1.0/24`).

Traffic between systems on the same subnet generally uses direct local communication rather than passing through the pfSense routing interface.

Therefore, pfSense firewall rules alone should not be treated as protection against direct same-subnet traffic.

---

## 7. Overall Firewall Assessment

The firewall review identified the following configuration:

| Firewall mechanism | Observed status |
|---|---|
| UFW | Inactive |
| nftables | Empty ruleset |
| iptables IPv4 | Default policies set to ACCEPT |
| iptables IPv6 | Default policies set to ACCEPT |

**Key findings:**

1. UFW is inactive.
2. No nftables rules were displayed.
3. IPv4 iptables uses ACCEPT policies for INPUT, FORWARD, and OUTPUT.
4. IPv6 iptables uses ACCEPT policies for INPUT, FORWARD, and OUTPUT.
5. The Ubuntu system has an active LAN interface with both IPv4 and IPv6 addressing.
6. Several network-facing services were identified in the separate Processes and Services assessment.

**Security implications:**

The inspected host firewall configurations do not provide effective restrictive filtering for the Ubuntu system.

This increases the importance of reviewing exposed services and implementing appropriate host-based firewall controls.

The absence of host-level filtering is particularly relevant for services listening on LAN and IPv6 interfaces.

---

## 8. Hardening Recommendations

1. Implement a host-based firewall policy using UFW or an appropriately managed nftables configuration.
2. Apply a default-deny incoming policy where operationally appropriate.
3. Explicitly allow only required inbound services and trusted source addresses.
4. Review IPv6 firewall policies separately to ensure equivalent protection.
5. Restrict unnecessary network-facing services and listening interfaces.
6. Validate firewall behaviour from other systems after implementation.
7. Consider the VMware network topology and same-subnet communication when designing firewall controls.

**Important:** These are recommendations only. No firewall rules or network configurations were modified on the assessed Ubuntu VM.

---

## 9. Assessment Limitations

- The checks document the firewall configuration visible through UFW, nftables, iptables, and ip6tables.
- They do not establish that the Ubuntu host is directly reachable from the internet.
- VMware NAT, pfSense, and other upstream network controls may provide additional filtering.
- Same-subnet traffic may bypass pfSense routing and firewall inspection.
- The presence of IPv6 link-local addressing does not independently establish external IPv6 reachability.
- No post-remediation validation was performed because the assessed system was intentionally left unchanged.

---

**Evidence category:** Firewall and Network Security  
**Target:** Ubuntu 24.04.2 LTS  
**Target IPv4:** `192.168.1.101`  
**Assessment type:** Linux Security Assessment & Hardening Recommendations