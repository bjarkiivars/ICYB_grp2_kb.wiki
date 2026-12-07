# Legacy Service Configuration

## Overview

Legacy service configuration vulnerabilities expose systems to attacks by:
- Running outdated, unpatched services with known vulnerabilities
- Enabling default, guest, or anonymous access
- Leaving unencrypted protocols active (Telnet, FTP, HTTP)
- Failing to change default credentials
- Exposing undocumented or hidden API endpoints
- Sharing files unauthenticated across networks
- Following "fail-open" security (allow by default instead of deny by default)

### Core Principle

**Fail-Safe Defaults**: Access decisions should be based on **permission** (allowlist) rather than **exclusion** (blacklist). **Default to DENY**—only enable what you need, with authentication.

The opposite (fail-open) is a critical vulnerability: allowing access by default and trying to block what's dangerous is weaker and leads to breaches.

---

## 1. Legacy Protocols: Cleartext Authentication & Data

### What It Is

Outdated protocols send credentials and data in cleartext (unencrypted), allowing anyone on the network to intercept them.

### Telnet (Port 23): The Obsolete Remote Shell

**What It Is:**
- Remote terminal access protocol from the 1960s
- Completely unencrypted
- Sends credentials and all data in plaintext

**Vulnerable Scenario:**
```
Client -> Telnet Server (unencrypted)
Login: admin
Password: secretpassword123

Network packet capture:
[CLEARTEXT] Login: admin
[CLEARTEXT] Password: secretpassword123
[CLEARTEXT] $ whoami
[CLEARTEXT] root
[CLEARTEXT] $ rm -rf /important/files
```

**Still Used In:**
- Old routers and network equipment
- IoT devices with legacy interfaces
- Older industrial control systems
- Outdated servers

**Why It's Dangerous:**
- **Credential Theft**: Anyone on network can read password
- **Command Injection**: Attacker can see and modify commands
- **System Compromise**: Full remote access with stolen credentials
- **Network Lateral Movement**: Access one device, pivot to others

### FTP (Ports 20/21): File Transfer Without Encryption

**What It Is:**
- File Transfer Protocol from 1971
- Completely unencrypted
- Control channel (21) and data channel (20) are separate

**Vulnerable Scenario:**
```
FTP Connection (unencrypted):
USER admin
PASS secretpassword123  ← Captured in cleartext
RETR /etc/passwd       ← File transfer begins
STOR /tmp/backdoor.sh  ← Upload malicious file
```

**Why It's Dangerous:**
- **Credential Theft**: Password sent in plaintext
- **File Interception**: Downloaded/uploaded files captured
- **Man-in-the-Middle**: Attacker can redirect files
- **Data Theft**: Complete file system access with stolen credentials

### UDP Protocols: No Authentication by Default

**What It Is:**
- UDP-based protocols often run with no authentication
- Cleartext by default
- Examples: DNS, NTP, SNMP, DHCP

**Vulnerable Scenarios:**
```
DNS (Port 53):
Query: example.com
Response: 192.0.2.1
↓
Attacker intercepts and returns attacker's IP
↓
User visits attacker's malicious site

SNMP (Port 161):
GET community_string@device.com
← Public string often "public" or "private"
← Attacker reads all device configuration

NTP (Port 123):
← No authentication, allows time manipulation
← Could cause log timestamp confusion, certificate validation issues
```

---

## 2. Default, Guest, or Anonymous Access

### What It Is

Services/systems allow access without credentials or with well-known default credentials that are never changed.

### Vulnerable Scenarios

**Scenario 1: Default Accounts Never Disabled**
```
System has well-known default accounts:

Linux/Unix:
- Username: root (exists on EVERY Linux system)
- Password: Often blank, "root", or "admin"

Web Applications:
- Username: admin
- Password: admin, password, 123456, or blank

Databases:
- MySQL: root with no password
- PostgreSQL: postgres with no password
- MongoDB: No authentication by default

Network Equipment:
- Cisco routers: admin/admin, admin/cisco
- HP/Aruba switches: admin/admin
- Printers: admin/admin or no password
```

**Attack:**
```
Attacker knows default credentials are common
Attacker tries on every system: admin/admin
↓
Success rate surprisingly high on legacy/poorly maintained systems
↓
Full system compromise
```

**Scenario 2: Anonymous/Guest Access**
```
FTP Anonymous:
FTP server allows login as "anonymous" with any password
↓
Attacker connects: USER anonymous
↓
Full access to file shares without credentials

SMB Guest Access:
SMB share allows guest login
↓
Attacker connects: net use \\server\share /user:guest ""
↓
Can read/write files without credentials

NFS No Auth:
NFS export with no authentication
↓
Any host on network can mount the share
↓
Access to all files
```

**Scenario 3: Wireless: Guest Network**
```
Rogue Access Point:
Attacker sets up fake "Starbucks-Guest" WiFi
↓
Client connects (expects guest access)
↓
Attacker intercepts all traffic
↓
Credentials, browsing, data all captured in cleartext
```

### Why It's Dangerous
- **No Credentials Needed**: Immediate access
- **Widespread**: Default credentials widely known
- **Persistence**: Often never changed
- **Privilege**: Often high privileges (root, admin)
- **Lateral Movement**: Use compromised system to access others

### Prevention: Fail-Safe Defaults

✅ **Strategy 1: Disable/Remove Default Accounts**
```
On installation/deployment:
1. Remove all unused default accounts
2. Rename critical accounts (don't call it "admin")
3. Force password change for any default accounts
4. Disable guest/anonymous access
5. Document which accounts are necessary

SSH Hardening:
- PermitRootLogin no              # Disable root login
- AllowUsers user1 user2          # Explicit whitelist
- PubkeyAuthentication yes        # Key-based only
- PasswordAuthentication no       # Disable passwords
- ChallengeResponseAuthentication no
```

✅ **Strategy 2: Explicit Allowlist (Not Blacklist)**
```python
# BAD: Default allow, try to block dangerous things
users = ALL_USERS - BLOCKED_USERS  # Still allows unknown accounts

# GOOD: Default deny, only allow what's needed
allowed_users = ['user1', 'user2', 'admin_account']
if username not in allowed_users:
    return 403  # Deny by default
```

✅ **Strategy 3: Disable Dangerous Services**
```
Services to disable on production:
- Telnet (use SSH instead)
- FTP (use SFTP or FTPS)
- HTTP (use HTTPS)
- Unencrypted protocols (NTP, DNS over cleartext)
- Anonymous/guest accounts
- Default services (unnecessary web interfaces)
```

✅ **Strategy 4: Restrict Access at Network Boundary**
```
Firewall rules:
- Block Telnet (port 23) at network edge
- Block FTP (ports 20/21) at network edge
- Block SMB/NetBIOS (445, 139) except internal
- Require VPN for remote access
- Whitelist necessary protocols only
```

---

## 3. Unauthenticated File Shares

### What It Is

File sharing services (NFS, SMB, FTP) are accessible without authentication or with guest access.

### Vulnerable Scenarios

**Scenario 1: NFS (Network File System) - No Authentication**
```
NFS export without authentication:
/exports/data        *(rw)  # Allow from any host, read-write

Attacker on network:
$ mount -t nfs server:/exports/data /mnt
$ ls /mnt
  - customer_data.xlsx
  - financial_records.csv
  - source_code/

$ cp -r /mnt/* /tmp/stolen/
↓
Complete data theft
```

**Scenario 2: SMB (Windows File Shares)**
```
Share with anonymous/guest access:
\\server\backups   (guest access allowed)

Attacker:
$ net view \\server
$ net use \\server\backups /user:guest ""
$ copy \\server\backups\database.sql c:\temp\

Stealing database backups, source code, documents
```

**Scenario 3: FTP Anonymous Login**
```
FTP server:
anonymous FTP allowed: YES

Attacker:
ftp> open server.com
ftp> user anonymous
ftp> cd /backups
ftp> mget *

Steals all backup files
```

**Real-World Example:**
```
Company deploys NFS share for "temporary" storage
Never changes default permissions (allow all)
Years later: Share still has guest access
Attacker discovers it, steals customer database
Millions of records compromised
```

### Why It's Dangerous
- **No Authentication**: Anyone can access
- **Network Discovery**: Shares often auto-discovered on networks
- **Data Theft**: Complete access to files
- **Lateral Movement**: Access to source code, configs, credentials

### Prevention: Secure File Sharing

✅ **Strategy 1: Require Authentication**
```
NFS (use NFSv4 with Kerberos):
/exports/data  192.168.1.0/24(rw,sync,no_root_squash,sec=krb5)

SMB:
net share backups /grant:DOMAIN\users,CHANGE
net share admin$ /delete  # Remove hidden admin share

FTP → SFTP:
Never use FTP, always use SFTP or FTPS
SFTP provides encryption + authentication
```

✅ **Strategy 2: Use Encryption**
```
FTP  → FTPS (FTP with TLS)
FTP  → SFTP (SSH File Transfer Protocol)
NFS  → NFS with TLS/ALPC

Encrypt the entire connection, not just credentials
```

✅ **Strategy 3: Network Isolation**
```
Only allow file sharing on internal networks
Block file sharing protocols at network boundary:
- Block SMB (445) from Internet
- Block NFS (111, 2049) from Internet  
- Block FTP (20/21) from Internet

Use VPN for remote access, not direct share exposure
```

✅ **Strategy 4: Proper Permissions**
```
Principle of Least Privilege:
- Only grant necessary permissions
- Read-only when possible
- Specific users, not "everyone"
- Review regularly

Linux:
chmod 750 /shared/files  # Only owner, group can access
chown user:group /shared/files

SMB:
Grant specific users, not "Everyone"
Remove "Everyone" from shares
```

---

## 4. Exposed or Undocumented Endpoints

### What It Is

API endpoints that exist but are not:
- Linked from the UI (hidden from normal users)
- Documented in API docs
- Protected with authentication
- Intended for end users

### Vulnerable Scenarios

**Scenario 1: Hidden Admin Endpoints**
```
Legitimate endpoint:
GET /api/users/profile  (requires auth)

Hidden endpoint:
GET /api/admin/users    (no auth required!)
↓
Returns all users + passwords

Attacker discovery:
1. Fuzzing common patterns: /api/admin/, /api/v1/admin/, etc.
2. JavaScript source reveals endpoint: /api/admin/settings
3. Burp Scanner finds unlinked endpoints
```

**Scenario 2: Old API Versions**
```
Modern API:
GET /api/v3/users/{id}  (requires auth)

Old API (not deprecated, still running):
GET /api/v1/users/{id}  (no auth!)
GET /api/v2/users       (broken auth check!)

Attacker:
$ curl /api/v1/users
← Returns all users unencrypted
```

**Scenario 3: Undocumented Debug Endpoints**
```
Developer left debug endpoint:
GET /_debug/vars      (returns all system variables)
GET /_admin/status    (returns system info, logged-in users)
GET /debug/logs       (returns application logs with secrets)

Attacker discovers via path traversal fuzzing
Gains system information, credentials, debug data
```

**Scenario 4: Test/Demo Endpoints**
```
Developers create for testing:
GET /api/test/reset-db        (deletes all data!)
GET /api/demo/create-admin    (creates admin account)
POST /api/test/set-auth       (bypasses authentication)

Never removed in production
Attacker calls these and compromises system
```

**Scenario 5: API Endpoints Without UI Controls**
```
DELETE /api/account/delete   (no UI button!)
POST /api/admin/create-user  (admin only, but no auth check)
PUT /api/settings/theme      (works, but API never called by UI)

Application doesn't link to them, but they exist
Attacker calls them directly and performs unintended actions
```

### Why It's Dangerous
- **Hidden from Review**: Security reviews may miss them
- **Forgotten Security**: Often lack authentication/authorization
- **Unintended Access**: Developers didn't expect external calls
- **Sensitive Operations**: Delete, admin, debug functions
- **Information Disclosure**: Debug endpoints reveal internal data

### Prevention: Eliminate Undocumented Endpoints

✅ **Strategy 1: Remove Unused Code**
```python
# Before deploying:
# - Remove debug endpoints
# - Remove old API versions
# - Remove test/demo code
# - Remove developer-only endpoints

# If needed: Behind feature flags
@feature_flag('debug_mode', default=False)
def debug_endpoint():
    return system_info()

# Or behind authentication + authorization
@require_auth
@require_role('internal_admin')
def debug_endpoint():
    return system_info()
```

✅ **Strategy 2: Document All Endpoints**
```
API Documentation must include:
- All endpoints (even internal ones)
- Authentication requirements
- Authorization (who can call)
- Parameters and responses
- Purpose and usage

Auto-generate from code (Swagger/OpenAPI)
```

✅ **Strategy 3: Security Audit Before Production**
```
Pre-deployment checklist:
✓ All endpoints authenticated
✓ All endpoints authorized
✓ No debug/test code in production
✓ No old API versions running
✓ No default endpoints enabled
✓ Endpoints logged and monitored
✓ Error messages don't reveal internals
```

✅ **Strategy 4: Endpoint Inventory**
```
Maintain list of all endpoints:
- Purpose
- Authentication required (Y/N)
- Authorization level
- Deprecation status
- Last review date

Example:
GET /api/users/{id}        | Required | User | Active    | 2024-12-01
DELETE /api/account/delete | Required | Self | Active    | 2024-10-15
GET /api/v1/users          | None     | None | Deprecated| Remove by 2025-01-01
```

✅ **Strategy 5: Monitor for Anomalies**
```python
# Log all API calls
def log_endpoint_call(endpoint, method, user, response_code):
    logger.info(f"{method} {endpoint} - User: {user} - Response: {response_code}")

# Alert on unusual patterns
if endpoint_access_count > threshold:
    alert_security_team(f"Unusual access to {endpoint}")

if error_rate > 50%:
    alert_security_team(f"High error rate on {endpoint}")
```

---

## 5. Insecure Network Protocols

### What It Is

Network services using unencrypted or weak authentication protocols.

### Common Vulnerable Protocols

| Protocol | Port | Issue | Alternative |
|----------|------|-------|-------------|
| **Telnet** | 23 | Cleartext auth & data | SSH |
| **FTP** | 20/21 | Cleartext auth & data | SFTP, FTPS |
| **HTTP** | 80 | Cleartext data | HTTPS |
| **SNMP v1/v2** | 161 | Weak auth (community strings) | SNMPv3 with encryption |
| **SMTP** | 25 | Cleartext, no auth | SMTPS with TLS |
| **NTP** | 123 | No auth | NTP with authentication |
| **DNS** | 53 | Cleartext, spoofing | DNSSec, DNS over TLS/HTTPS |

### Prevention: Encrypt & Authenticate Everything

✅ **TLS/SSL for All Data in Transit**
```
Require HTTPS for all web traffic
Require TLS for all network protocols
No exceptions for "internal" networks
```

✅ **Disable Unencrypted Protocols**
```
Disable: Telnet, FTP, HTTP, unencrypted SNMP
Enable: SSH, SFTP, HTTPS, SNMPv3

Firewall rule:
DROP all Telnet (23)
DROP all FTP (20/21) from Internet
DROP all HTTP (80) except redirect to HTTPS
```

---

## 6. The Fail-Safe Defaults Principle

### What It Is

Security decisions should default to **DENY** and explicitly **allow** what's needed—not the reverse.

### Good vs. Bad Configuration

**BAD: Fail-Open (Allow by Default)**
```
# Default allow, try to block bad things
firewall_rules:
  - ALLOW all traffic
  - DENY port 445 (SMB)
  - DENY port 23 (Telnet)
  - DENY port 20/21 (FTP)

Problem: If we forget to block something, it's open!
```

**GOOD: Fail-Safe (Deny by Default)**
```
# Default deny, explicitly allow what's needed
firewall_rules:
  - DENY all traffic
  - ALLOW port 443 (HTTPS)
  - ALLOW port 22 (SSH)
  - ALLOW port 53 (DNS)

Problem if forgotten: Service doesn't work, users complain
Better to have too-restricted than too-open
```

### Application Level

**BAD: Allow by Default**
```python
def access_resource(user):
    if user in blocked_list:
        return 403
    return grant_access()  # Allow everyone else!
```

**GOOD: Deny by Default**
```python
def access_resource(user):
    if user in allowed_list:
        return grant_access()
    return 403  # Deny everyone else
```

### Why It Works
- **Errors are visible**: If you forget to allow something, users complain immediately
- **Security is preserved**: If you forget to deny something, only security notices (too late)
- **Better economics**: Better to be over-cautious than over-permissive

---

## 7. Discovery & Exploitation of Legacy/Exposed Services

### How Attackers Find Them

**Network Scanning:**
```bash
# Nmap scan reveals open ports
nmap -p- server.com
↓
22/tcp   open  ssh
23/tcp   open  telnet        ← Legacy!
80/tcp   open  http
443/tcp  open  https
445/tcp  open  microsoft-ds  ← SMB exposed!

# Service version detection
nmap -sV server.com
↓
Port 23: Telnet Version 1.5 (Cisco Router) ← Known defaults!
Port 445: Samba 3.0.0 (Vulnerable)        ← Known exploits!
```

**Web Crawling:**
```
Attacker browses site
Checks JavaScript for API endpoints
Fuzzes common paths: /admin, /api/v1, /debug
Discovers hidden endpoints
```

**Default Credential Lists:**
```
Attacker tries common defaults:
- admin/admin
- root/password
- cisco/cisco
- admin/12345

Success rate on legacy systems: surprisingly high
```

---

## 8. Real-World Examples

### Telnet & Unencrypted Services
- **Many routers/switches**: Still have Telnet enabled
- **Industrial systems**: Often run Telnet for "simplicity"
- **Result**: Complete compromise with known defaults

### FTP Exposure
- **Anonymous FTP**: Public backup servers exposed
- **Result**: Data theft, source code leakage

### SMB Exposure (EternalBlue)
- **WannaCry (2017)**: Exploited SMBv1 vulnerability
- **Result**: 200K+ computers infected globally
- **Lesson**: Keep SMB blocked, enforce SMBv2+

### Default Credentials
- **Shodan.io searches**: "default password"
- **Result**: Thousands of devices still using admin/admin

---

## 9. Legacy Service Testing Checklist

### For Each Service/Endpoint:

✅ Does it run outdated/unpatched software?
✅ Can you access it with default credentials?
✅ Does it support unencrypted protocols (Telnet, FTP, HTTP)?
✅ Can you access it anonymously or as "guest"?
✅ Are there undocumented endpoints?
✅ Are old API versions still running?
✅ Are debug endpoints accessible?
✅ Are there hidden admin functions?
✅ Is it exposed at network boundary (should be internal)?
✅ Does it require authentication?
✅ Does it encrypt data in transit?
✅ Are error messages revealing internals?
✅ Are there test/demo accounts active?
✅ Is it documented in security review?

---

## 10. Key Takeaways

✅ **Replace legacy protocols** (Telnet→SSH, FTP→SFTP, HTTP→HTTPS)
✅ **Disable default accounts** and change default credentials
✅ **Fail-Safe Defaults**: Deny by default, allow what's needed
✅ **Never allow anonymous/guest access** without explicit need
✅ **Secure file shares** with authentication & encryption
✅ **Document all endpoints** (remove undocumented ones)
✅ **Audit before deployment** for forgotten debug code
✅ **Network isolation**: Block legacy protocols at boundary
✅ **Regular inventory**: Know what services run where
✅ **Monitoring**: Alert on use of old protocols/suspicious endpoints

---

## Resources

**OWASP**: Using Components with Known Vulnerabilities
**CWE-269**: Improper Access Control
**CWE-284**: Improper Access Control
**CWE-798**: Use of Hard-Coded Credentials
**NIST Cybersecurity Framework**: Asset Management, Access Control
**CISA**: Securing Legacy Systems

---

**Sources**: ICYB_grp2_kb Wiki - Computer-Networks-(Part-2).md, Lecture-11---‐-Principles-of-Defense.md, Web-Security.md
