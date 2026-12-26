# Privilege Escalation – Evidence

## 1. Overview

This document records evidence collected during the privilege-escalation assessment of the Ubuntu 24.04.2 LTS target system.

The assessment focused on identifying potentially unsafe privilege configurations and permissions that could allow an unprivileged user to obtain elevated privileges.

The following areas were reviewed:

- Sudo privileges.
- SUID and SGID executables.
- Linux capabilities.
- Privileged file and directory permissions.
- Cron jobs and scheduled tasks.
- Systemd timers.
- Service execution paths.
- Environment PATH configuration.

All checks were performed for assessment purposes. No privilege-escalation attempts or system modifications were performed.

---

## 2. Sudo Privileges

### Observation

The `ubuntu` account belongs to the `sudo` group.

The following command was used to inspect its sudo permissions:

`sudo -l -U ubuntu`

**Observed output:**

```text
(ALL : ALL) ALL
```

### Security Implication

The account has unrestricted sudo privileges, allowing it to execute commands as any user, including root, subject to normal sudo authentication and policy controls.

This is a significant administrative privilege.

It is not, by itself, evidence of a privilege-escalation vulnerability. However, administrative access should be restricted to trusted users and reviewed periodically.

---

## 3. SUID and SGID Executables

### Observation

The system's SUID and SGID executables were enumerated and reviewed.

One identified executable was:

```text
-rwsr-xr-- 1 root dip ... /usr/sbin/pppd
```

Its permissions indicate that the SUID bit is set and the executable is owned by root.

The package ownership check identified the executable as belonging to the `ppp` package.

### Package Verification

**Command:**

`sudo dpkg -V ppp`

**Output:**

No output.

### Security Implication

The `pppd` executable has SUID-root permissions, which allow it to run with the file owner's effective privileges when executed.

Its presence warrants review because SUID-root programs can introduce privilege-escalation risk if they contain exploitable flaws or unsafe configurations.

However:

- The executable is package-managed.
- The selected package verification check reported no differences.
- No running `pppd` process or corresponding active service was identified during the earlier service assessment.

The available evidence does not establish that this executable is vulnerable or exploitable.

---

## 4. Linux Capabilities

### Observation

Linux capabilities assigned to selected executables were reviewed.

The assessment included:

- `snap-confine`
- `gst-ptp-helper`
- `ping`
- `mtr-packet`

### Security Implication

Linux capabilities provide specific privileges without necessarily granting a process full root privileges.

Some capabilities can create security risks when assigned unnecessarily or combined with unsafe execution conditions.

The reviewed assignments did not establish a confirmed privilege-escalation path.

Capability assignments should nevertheless be periodically reviewed to ensure they remain necessary.

---

## 5. Privileged File and Directory Permissions

### Observation

Relevant privileged executables, files, and parent directories were reviewed for ownership and write permissions.

No identified finding established that an ordinary user could modify the reviewed root-owned privileged resources.

### Security Implication

Writable privileged executables, configuration files, or parent directories can create opportunities for privilege escalation.

No such exploitable permission issue was confirmed within the reviewed resources.

This conclusion is limited to the files and directories examined during the assessment.

---

## 6. Cron Jobs and Scheduled Tasks

### Observation

Cron-related directories and scheduled scripts were reviewed for potentially unsafe permissions.

No problematic permissions were identified in the reviewed scheduled-task resources.

### Security Implication

Scheduled tasks running with elevated privileges can become privilege-escalation opportunities if their scripts, executables, or parent directories are writable by unprivileged users.

No such condition was confirmed in the reviewed resources.

---

## 7. Systemd Timers

### Observation

Systemd timers were enumerated and reviewed.

The earlier assessment identified 18 systemd timers.

Their associated services and execution resources were considered during the privilege-escalation review.

### Security Implication

Systemd timers can execute services with elevated privileges. Unsafe permissions on their associated unit files, scripts, or executables may create privilege-escalation opportunities.

No confirmed exploitable timer-related permission issue was identified.

---

## 8. Service Execution Paths

### Observation

Service execution paths and relevant resources were reviewed for unsafe write permissions.

No confirmed condition was identified in which an unprivileged user could modify a reviewed privileged service executable or its execution path.

### Security Implication

A privileged service that executes user-writable scripts or binaries may provide a privilege-escalation opportunity.

The reviewed resources did not establish such a path.

This does not constitute an exhaustive review of every service dependency or runtime execution condition.

---

## 9. Environment PATH Security

### Observation

The environment PATH configuration was reviewed for unexpected writable directories and current-directory entries.

No unexpected writable PATH directories or current-directory entries were identified in the reviewed configuration.

### Security Implication

An unsafe PATH configuration can allow an attacker to influence command resolution when privileged scripts or processes execute commands without using absolute paths.

No such issue was confirmed in the reviewed PATH configuration.

---

## 10. Consolidated Assessment Findings

| Assessment Area | Observation | Result |
|---|---|---|
| Sudo privileges | `ubuntu` has unrestricted sudo access | Administrative privilege identified |
| SUID/SGID | `pppd` has SUID-root permissions | Requires awareness and review |
| Package integrity | No differences reported for checked `ppp` package | No discrepancy identified |
| Linux capabilities | Selected executable assignments reviewed | No confirmed escalation path |
| Privileged permissions | Reviewed resources showed no identified unsafe write permissions | No issue confirmed |
| Cron jobs | Reviewed scheduled-task resources | No issue confirmed |
| Systemd timers | 18 timers identified and reviewed | No issue confirmed |
| Service execution paths | Reviewed for unsafe writable resources | No issue confirmed |
| PATH security | No unexpected writable directories or current-directory entries identified | No issue confirmed |

---

## 11. Assessment Conclusion

The privilege-escalation assessment identified several security-relevant configurations, including unrestricted sudo access for the `ubuntu` account and a package-managed SUID-root `pppd` executable.

These configurations warrant appropriate administrative review but do not independently demonstrate an exploitable vulnerability.

The reviewed Linux capabilities, privileged file permissions, scheduled tasks, systemd timers, service execution paths, and PATH configuration did not reveal a confirmed privilege-escalation path.

No successful privilege escalation, unauthorized privilege acquisition, or exploitation was demonstrated during this assessment.

The findings should be interpreted within the scope of the resources and configurations examined. They do not establish that every possible privilege-escalation technique or attack path has been ruled out.

No remediation or configuration changes were performed on the assessed Ubuntu system.