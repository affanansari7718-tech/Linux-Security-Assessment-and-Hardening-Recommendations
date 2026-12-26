# SSH Security – Evidence

## 1. SSH Package Installation Status

**Command:**
```bash
dpkg -l openssh-client openssh-server
```

**Actual output:**
```text
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/Half-inst/Half-inst/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name           Version              Architecture Description
+++-==============-====================-============-===============================================================
ii  openssh-client 1:9.6p1-3ubuntu13.20 amd64        secure shell (SSH) client, for secure access to remote machines
un  openssh-server <none>               <none>       (no description available)
```

**Observation:**

- `openssh-client` is installed.
- `openssh-server` is not installed.
- The system has SSH client functionality available for initiating remote SSH connections.
- The OpenSSH server package required to provide SSH server functionality is absent.

---

## 2. SSH Service Availability

**Command:**
```bash
systemctl status ssh.service --no-pager
```

**Actual output:**
```text
Unit ssh.service could not be found.
```

**Observation:**

The SSH systemd service unit was not found.

This is consistent with the absence of the OpenSSH server package. No OpenSSH server service is available through this systemd unit.

---

## 3. Security Assessment

The assessment confirmed that the Ubuntu system has the OpenSSH client installed but does not have the OpenSSH server package installed.

Consequently, the system is not configured to provide inbound SSH access through the standard OpenSSH server service.

**Security implications:**

1. The absence of an SSH server reduces the system's inbound SSH attack surface.
2. SSH client functionality remains available for outbound remote connections.
3. SSH server-specific configuration and hardening controls are not applicable to the current installation.

**Recommendations:**

- Keep the OpenSSH server uninstalled if inbound SSH administration is not required.
- If SSH server functionality is introduced in the future, configure key-based authentication, restrict permitted users, disable unnecessary authentication methods, and apply appropriate access controls.
- Monitor installed remote-access services to ensure that only required services are enabled.

---

## 4. Assessment Limitations

This check focused on the OpenSSH client and server packages and the standard `ssh.service` systemd unit.

It does not establish the absence of every possible remote-access service or alternative SSH implementation on the system.

No SSH packages or service configurations were modified during this assessment.

---

**Evidence category:** SSH Security  
**Target:** Ubuntu 24.04.2 LTS  
**Assessment type:** Linux Security Assessment & Hardening Recommendations