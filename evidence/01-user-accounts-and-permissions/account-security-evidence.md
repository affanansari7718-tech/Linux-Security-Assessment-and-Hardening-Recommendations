# Evidence 01 – User Accounts, Groups & Permissions

## 1. Account Identity and Group Membership

**Command:**
`id ubuntu`

**Output:**
```text
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),114(lpadmin)
```

**Observation:** The ubuntu account belongs to the sudo group and has administrative privileges.

## 2. Sudo Privileges

**Command:**
`sudo -l -U ubuntu`

**Relevant output:**
```text
User ubuntu may run the following commands on ubuntu-VMware-Virtual-Platform:
    (ALL : ALL) ALL
```

**Observation:** The account has unrestricted sudo privileges.

## 3. Password Aging Policy

**Command:**
`sudo chage -l ubuntu`

**Output:**
```text
Last password change                 : Sep 16, 2025
Password expires                     : never
Password inactive                    : never
Account expires                      : never
Minimum number of days between password change : 0
Maximum number of days between password change : 99999
Number of days of warning before password expires : 7
```

**Observation:** No regular password expiration is enforced.

## 4. Authentication File and SSH Directory Permissions

**Command:**
`sudo stat -c '%A %a %U:%G %n' /etc/passwd /etc/shadow /etc/group /etc/gshadow /home/ubuntu /home/ubuntu/.ssh /home/ubuntu/.ssh/authorized_keys`

**Output:**
```text
-rw-r--r-- 644 root:root /etc/passwd
-rw-r----- 640 root:shadow /etc/shadow
-rw-r--r-- 644 root:root /etc/group
-rw-r----- 640 root:shadow /etc/gshadow
drwxr-x--- 750 ubuntu:ubuntu /home/ubuntu
drwx------ 700 ubuntu:ubuntu /home/ubuntu/.ssh
-rw------- 600 ubuntu:ubuntu /home/ubuntu/.ssh/authorized_keys
```

**Observation:** Authentication databases and SSH-related files have appropriately restricted permissions.

## 5. SUID-root Executable Review

**Command:**
`stat -c '%A %a %U:%G %n' /usr/sbin/pppd`

**Output:**
```text
-rwsr-xr-- 4754 root:dip /usr/sbin/pppd
```

**Observation:** The executable has SUID-root permissions.

## 6. Package Ownership

**Command:**
`dpkg -S /usr/sbin/pppd`

**Output:**
```text
ppp: /usr/sbin/pppd
```

**Observation:** The executable belongs to the installed ppp package.

## 7. Package Integrity Verification

**Command:**
`sudo dpkg -V ppp`

**Output:**
```text
No output
```

**Observation:** No package verification discrepancies were reported for the checked files.

## 8. Empty Password Field Check

**Command:**
`sudo awk -F: '($2 == "") {print $1}' /etc/shadow`

**Output:**
```text
No output
```

**Observation:** No accounts with empty password fields were identified.

---

## Evidence Conclusion

The collected evidence supports the assessment of account privileges, password-aging policy, authentication file permissions, and the reviewed SUID-root executable.

No unexpected account configuration or empty password fields were identified through these checks.

The presence of unrestricted sudo privileges and a SUID-root executable was evaluated in the context of their intended administrative and package-managed roles.

**Assessment Result:** No confirmed account-related vulnerability was established through these checks.

**Evidence Type:** Command-line assessment output