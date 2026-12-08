# Castellan: Keep Foundations Defender

## Overview

The **Castellan** is the team member responsible for hardening the **Cellars** (the host infrastructure) during the Defend the Flag exercise. While other roles focus on patching web services and capturing banners, the Castellan ensures the foundation of the Hold is secure against privilege escalation and system-level attacks.

## Responsibilities

### Primary Focus: Host Hardening
The Castellan owns the defense and configuration of:
- **Users and permissions** - Manage user accounts and access control
- **Scheduled jobs** (cron tasks) - Identify and secure automated processes
- **File permissions** - Restrict access to sensitive files and executables
- **System configuration** - Harden the base OS against privilege escalation

**Related Wiki**: [[Host-Hardening]]

### Key Objective: Pass the Cellars Audit
- **When**: Day 2 at 16:00 (once at the end of defensive phase)
- **What**: The Castellan's audit checks **4 independent hardening items**
- **Scoring**: Each item passed = 10 points (0-40 points total toward defense score)
- **Impact**: This is **defense-only** — there is no banner to capture here, but it's critical for overall team score

## What to Look For & Fix

### Host Misconfiguration Types to Address

#### 1. **SUID Programs**
- **Vulnerability**: Programs with the SUID bit set that run as root can be exploited
- **Fix**: Remove SUID bit from unnecessary programs; use `chmod u-s <file>` to strip it
- **Check**: `find / -perm -4000 2>/dev/null` to list all SUID programs
- **Background**: See [[Host-Hardening]] section 1 for detailed explanation of SUID/SGID

#### 2. **Over-Broad Sudo Rules**
- **Vulnerability**: Excessive `sudo` privileges allow privilege escalation
- **Fix**: Review `/etc/sudoers` and restrict privileges to only what's needed
- **Example Bad**: `player ALL=(ALL) NOPASSWD: ALL`
- **Example Good**: `player ALL=(ALL) NOPASSWD: /usr/sbin/systemctl`
- **Related Threat**: [[Broken Access Control]]

#### 3. **World-Writable Scripts Run as Root**
- **Vulnerability**: Timer/cron jobs running writable scripts as root can be hijacked
- **Fix**: Restrict write permissions on scripts; use `chmod 755` instead of 777
- **Check**: `find /home -perm -002 -type f 2>/dev/null` to find world-writable files
- **Check cron**: `ls -la /etc/cron.*` and `crontab -l`
- **Related**: [[Host-Hardening]] - Principle of Least Privilege

#### 4. **Secrets in Readable Files**
- **Vulnerability**: API keys, passwords, or tokens left in world-readable files
- **Fix**: Restrict file permissions with `chmod 600` or `chmod 640`
- **Check**: `find /home -perm -004 -type f 2>/dev/null` to find world-readable files
- **Look in**: `.bash_history`, `.ssh/`, config files, application data directories
- **Related Threat**: [[Information-Exposure]]

---

## STRIDE Threat Model Context

The Castellan's work directly addresses **Elevation of Privilege** threats from the [[STRIDE-Threat-Model]]:

| STRIDE Threat | How Castellan Mitigates |
|---|---|
| **Spoofing** | Securing authentication via proper user permissions |
| **Tampering** | Preventing unauthorized modification of binaries/configs |
| **Elevation of Privilege** | **PRIMARY FOCUS**: Remove SUID abuse, fix sudo misconfigs, harden file permissions |
| **Information Disclosure** | Restrict access to sensitive files and credentials |
| **Denial of Service** | Secure cron/scheduled jobs from hijacking |

---

## Daily Workflow

### Day 1: Council (Planning)
- Research privilege escalation techniques from Lab 5
- Review the [[STRIDE-Threat-Model]], especially Elevation of Privilege
- Study [[Broken Access Control]], [[Host-Hardening]], and [[Information-Exposure]]
- Understand the four hardening audit items
- Create a checklist of what needs to be audited on Day 2
- Plan tools and commands you'll use to find vulnerabilities

### Day 2: The Mending (Defense Only)
1. **Enumerate** the host for misconfigurations:
   - Run privilege escalation checks (find SUID, sudo issues)
   - Review all SUID binaries with `find / -perm -4000 2>/dev/null`
   - Audit `/etc/sudoers` and `/etc/sudoers.d/`
   - Check cron jobs (`/etc/cron.*`, `crontab -l`) and systemd timers
   - Scan for readable secrets and config files
   - See [[Host-Hardening]] for detailed vulnerability patterns

2. **Document** every finding in the war log:
   - What was found (vulnerability type)
   - Why it's a vulnerability (threat model reference)
   - How you fixed it (exact commands)
   - Commands used (for reproducibility)

3. **Harden** each issue found:
   - Remove or restrict SUID bits
   - Tighten sudo rules
   - Fix file permissions (principle of least privilege)
   - Remove/rotate exposed secrets
   - **Important**: Test that services still work after each change

4. **Verify** before 16:00 cutoff:
   - Re-run audit checks to confirm fixes
   - Ensure no changes broke application functionality
   - Keep backups of original files in case rollback is needed

### Day 3: The Melee (Defense Continues)
- Monitor logs for intrusion attempts
- Be ready to re-patch any breaches discovered by attackers
- Maintain the hardened state while other team members attack rivals

---

## Tools You'll Need

**Available on the Hold:**
- `find` - Search for files by permissions/attributes
- `chmod` - Change file permissions
- `sudo` - Review sudoers configuration
- `crontab` - Check scheduled jobs
- `ls -la` - Inspect file ownership and permissions
- `vim`/`nano` - Edit configuration files
- `chown`/`chgrp` - Change file ownership
- `visudo` - Safely edit sudoers

**On Your Laptop (if needed):**
- `ssh` - Connect to the Hold
- Privilege escalation checklist (from Lab 5 materials)

---

## Best Practices

1. **Keep a detailed war log** - Record every change and how to undo it
2. **Backup before editing** - `cp /etc/sudoers /etc/sudoers.bak` before changes
3. **Test after each fix** - Verify services still work
4. **Don't overcomplicate** - Security hardening shouldn't break the system
5. **Coordinate with team** - Use the shared playbook roles system; don't have multiple people editing system files simultaneously
6. **Know your tools** - Read man pages (`man sudo`, `man chmod`, `man find`) to understand syntax
7. **Apply Principle of Least Privilege** - Every user, process, and program should have only the minimum permissions needed

---

## Collaboration with Other Roles

| Role | Focus | How They Help Castellan |
|---|---|---|
| **Masons** | Web service vulnerabilities | Focus on application bugs; Castellan handles OS-level issues |
| **Raiders** | Capturing flags through attacks | May help test if privilege escalation bypasses still work |
| **Watch** | Monitoring and logging | Will alert Castellan of system-level intrusion attempts |

---

## Threat Categories by Role

The [[STRIDE-Threat-Model]] shows all security threats. The Castellan primarily owns:
- [[Host-Hardening]] - Direct responsibility
- [[Broken Access Control]] - File permissions, sudoers
- [[Information-Exposure]] - Secrets in readable files
- [[Legacy-Services-Configuration]] - Service permission hardening

Other roles handle:
- [[Injection-Vulnerabilities]] (Masons - web focus)
- [[Authentication-Sessions]] (Masons - application level)
- [[Broken Access Control]] - Application-level access control (Masons)

---

## Scoring Impact

- **Day 2 Cellars Audit**: Up to 40 points (basis for defense score)
- **Day 3 Service Availability**: 20 points (host must stay operational)
- **Day 3 Flag Defense**: 50 points (keep banners protected; Cellars hardening helps defense)

**Total potential Castellan contribution: 110 points** out of 240 max

---

## References & Related Pages

**Core Lab 11 Content:**
- Lab 11 Sections 5.4 and 5.7 (Cellars and hardening types)
- Lab 5 (Privilege Escalation techniques)

**Wiki Resources:**
- [[Host-Hardening]] - Detailed host security vulnerabilities
- [[STRIDE-Threat-Model]] - Security threat categorization
- [[Broken-Access-Control]] - Permission and access control issues
- [[Information-Exposure]] - Data security and secret leaks
- [[Legacy-Services-Configuration]] - Service misconfiguration
- [[Injection-Vulnerabilities]] - Code injection attack patterns

**Unix Man Pages:**
- `man chmod` - File permission changes
- `man sudo` - Super-user privileges
- `man find` - File search and filtering
- `man crontab` - Scheduled job configuration
- `man ls` - File listing and attributes
