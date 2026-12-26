# Linux Security Assessment – Commands Reference

## 1. Introduction

This document provides a reference to selected Linux commands used during the security assessment of the Ubuntu 24.04.2 LTS system.

The commands are organized by assessment category and describe their primary purpose.

This is a curated reference, not an exhaustive record of every command executed during the project.

## 2. User Accounts, Groups & Permissions

### User and Group Information

**Display user identity and group memberships**

`id ubuntu`

**Review user account information**

`getent passwd ubuntu`

**Review sudo privileges**

`sudo -l`

**Inspect important account files and permissions**

`stat -c '%A %a %U:%G %n' /etc/passwd /etc/shadow /etc/group /etc/gshadow`

### File Permissions and Privileged Executables

**Inspect directory permissions**

`stat -c '%A %a %U:%G %n' /home/ubuntu /home/ubuntu/.ssh`

**Search for SUID and SGID executables**

`sudo find / -type f \( -perm -4000 -o -perm -2000 \) -print 2>/dev/null`

**Review file capabilities**

`sudo getcap -r / 2>/dev/null`

## 3. Processes, Services & System Security

### Process and Service Review

**Display running processes**

`ps aux`

**List active system services**

`systemctl list-units --type=service --state=running`

**List enabled service units**

`systemctl list-unit-files --type=service --state=enabled`

**Review listening network sockets**

`sudo ss -tulpn`

### Service Configuration

**Inspect systemd service properties**

`systemctl show nginx.service`

**Review effective systemd configuration**

`systemd-analyze cat-config systemd/journald.conf`

**Validate Samba configuration**

`testparm -s`

## 4. SSH Configuration & Security

**Check whether the SSH service exists**

`systemctl status ssh.service`

**Check installed OpenSSH packages**

`dpkg -l 'openssh-*'`

**Check whether the SSH server package is installed**

`dpkg -s openssh-server`

These checks help establish whether an SSH server is installed and available for inbound remote access assessment.

## 5. Firewall & Network Security

### Host Firewall

**Check UFW status**

`sudo ufw status verbose`

**Inspect nftables rules**

`sudo nft list ruleset`

**Inspect iptables policies and rules**

`sudo iptables -L -n -v`

### Network Configuration

**Display interface addresses**

`ip addr`

**Display routing information**

`ip route`

**Display neighbour and ARP information**

`ip neigh`

### Network Scanning

**Perform a TCP port scan**

`sudo nmap -sS -sV 192.168.1.101`

**Review common UDP services**

`sudo nmap -sU --top-ports 100 192.168.1.101`

**Check IPv6 exposure**

`nmap -6 -sT -sV fe80::20c:29ff:fe6d:b920%eth0`

Network scans should only be performed against systems within the authorized assessment scope.

## 6. Security Logs & Auditing

### Journal Review

**Check journal storage usage**

`journalctl --disk-usage`

**List available boot records**

`journalctl --list-boots`

**Review kernel messages**

`journalctl -k`

**Review logs from the current boot**

`journalctl -b`

### Authentication Records

**Review recent login records**

`last`

**Review failed login records**

`sudo lastb`

### Logging Services

**Check journald service status**

`systemctl status systemd-journald`

**Check rsyslog service status**

`systemctl status rsyslog`

**Check auditd service status**

`systemctl status auditd`

## 7. Privilege Escalation Risk Assessment

### Capabilities and Package Integrity

**Review file capabilities**

`sudo getcap -r /`

**Verify selected installed packages**

`sudo dpkg -V snapd libgstreamer1.0-0`

### Scheduled Tasks

**Review system cron directories**

`ls -la /etc/cron.d /etc/cron.daily /etc/cron.hourly /etc/cron.weekly /etc/cron.monthly`

**List systemd timers**

`systemctl list-timers --all`

### PATH and Permissions

**Display the current user's PATH**

`echo "$PATH"`

**Inspect PATH directory permissions**

`namei -l /usr/local/sbin /usr/local/bin /usr/sbin /usr/bin /sbin /bin`

**Inspect selected executable permissions**

`stat -c '%A %a %U:%G %n' /usr/lib/sysstat /usr/lib/sysstat/debian-sa1 /usr/sbin/invoke-rc.d`

## 8. Important Notes

- Commands requiring administrative privileges were executed with `sudo` where appropriate.
- Some commands may produce different output depending on installed packages, service states, and system configuration.
- Network scanning was restricted to the authorized virtual lab.
- Command output must be interpreted in context rather than treated as automatic proof of a vulnerability.
- This reference includes selected representative commands and does not claim to contain every command used during the assessment.