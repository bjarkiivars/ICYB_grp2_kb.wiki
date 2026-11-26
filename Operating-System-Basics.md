# Operating System Basics

## What is an Operating System?

### The Kernel
- Core component of the OS.
- Runs in **Kernel Mode (Privileged Mode)**.
- Has direct access to hardware and memory.
- Acts as a bridge between applications and hardware.

### User Space
- Where applications execute.
- Runs in **User Mode (Restricted Mode)**.
- Cannot directly access hardware.

## Core Functions of an OS

### 1. Abstraction

**Problem**
- Hardware interfaces are complex and inconsistent.

**Solution: System Calls**
- OS wraps hardware functionality in software APIs.
- APIs are hardware-independent.
- Functions such as `printf()` and `fopen()` eventually trigger system calls.
- OS temporarily switches into Kernel Mode to perform privileged operations.

### 2. Resource Management

**Problem**
- CPU, memory, and I/O resources are finite.

**Solution: Multiplexing**

#### Time Multiplexing
- CPU time is shared among processes.

#### Space Multiplexing
- RAM and storage are divided among users and processes.

#### Isolation
- Prevents one process from interfering with another.

---

# Key Functionalities

## Process Management

### Program vs Process

**Program**
- Static instructions stored on disk.

**Process**
- Program currently executing in memory.
- Has registers, stack, and program counter state.

### Context Switching

The OS:

1. Stops the current process.
2. Saves the CPU state in a **Process Control Block (PCB)**.
3. Loads the next process's saved state.

**Result:** Creates the illusion of parallel execution.

---

## Memory Management

### Virtual Memory

#### Address Spaces
- Each process sees its own contiguous memory space.

#### Address Translation
- MMU (Memory Management Unit) translates virtual to physical addresses.

#### Protection
- Processes cannot access each other's memory.
- User processes cannot access kernel memory.

#### Segmentation Fault (Segfault)
Occurs when a process accesses an invalid or unmapped address.

---

## I/O and Interrupt Management

I/O operations are much slower than CPU operations.

### Typical Flow

1. Process requests I/O through a system call.
2. OS places process in waiting state.
3. CPU executes another process.
4. Hardware generates an interrupt when ready.
5. OS executes an Interrupt Service Routine (ISR).
6. Original process returns to the ready queue.

---

## File Systems and Storage

### Physical View
- Storage consists of blocks (sectors).

### Logical View
- OS provides:
  - Files
  - Directories
  - Paths

### Responsibilities
- Map files to storage blocks.
- Manage metadata.
- Maintain consistency (journaling).

---

## Protection Mechanisms

### Privilege Rings

#### Ring 0 (Kernel Mode)
- Full hardware access.
- Can manipulate memory and interrupts.

#### Ring 3 (User Mode)
- Restricted access.
- Cannot directly access hardware.

#### Traps
- Illegal privileged operations cause the CPU to transfer control to the OS.

---

# Common Operating Systems

## Unix / Linux

### Unix Philosophy
> Everything is a file.

- Hardware, sockets, and data use file descriptors.
- Small tools connected through pipelines.

### Linux
- Kernel created by Linus Torvalds (1991).
- Monolithic architecture.
- Drivers run in kernel space.

### Linux Distribution
Includes:
- Linux kernel
- GNU utilities
- Package manager
- Desktop environment

### macOS
- Based on Darwin (XNU kernel).
- Certified UNIX implementation.

---

## Windows

### Registry
- Centralized configuration database.
- Unlike Unix text-based configuration files.

### Object-Based Resource Model
- Resources represented as objects.
- Access controlled through handles.
- Permissions checked when handles are created.

---

# Operating Systems and Security

## Trusted Computing Base (TCB)

### Definition
All hardware, firmware, and software responsible for enforcing security policies.

### OS Responsibilities

Acts as a gatekeeper between:

#### Subjects
- Users
- Processes

#### Objects
- Files
- Hardware

### Access Control Checks

1. Authentication
2. Authorization

### Complete Mediation
Every access request should be checked.

---

## Authentication

### Identification
Claiming an identity.

Example:
- Username

### Verification
Proving that identity.

Examples:
- Password
- Biometric
- Cryptographic key

### Password Storage

#### Hashing
- Passwords should never be stored in plaintext.
- Cryptographic hashes are stored instead.

Authentication process:

```text
InputHash = Hash(UserInput)

If InputHash == StoredHash
    Access Granted
```

---

## Access Control

### DAC (Discretionary Access Control)

- Resource owners determine permissions.
- Typical Linux file permissions (`chmod`).

**Risk**
- Malware running as the user inherits their rights.

### MAC (Mandatory Access Control)

- System policy determines permissions.
- Users cannot override rules.

Examples:
- SELinux
- iOS
- Android

---

## Principle of Least Privilege

### Golden Rule

A process should have only the minimum privileges required.

### Benefits

- Limits attack impact.
- Reduces blast radius after compromise.
- Enforced through User Mode and Kernel Mode separation.

---

## System Logs

### Purpose
Record system activity.

### Examples

- Login attempts
- sudo usage
- Crashes
- Service output

### Locations

#### Linux
- `/var/log/`
- systemd journal

#### macOS
- Unified Log
- `/var/log/`

#### Windows
- Event Viewer
- `.evtx` files

### Forensics

Logs are often the first source examined after an incident.

### Limitation

Local administrators may modify logs.

---

## Auditing and File Integrity Monitoring

### System Auditing

Tracks:
- System calls
- Security-relevant actions

Example:

```text
Process attempted:
open("/etc/shadow")
```

### File Integrity Monitoring (FIM)

Detects modification of critical files using checksums and hashes.

---

# Common Vulnerabilities and Exploits

## Buffer Overflow

### Cause
- Lack of bounds checking.
- Common in C/C++.

### Attack

Attacker overwrites:
- Stack memory
- Return addresses

### Mitigations

#### ASLR
- Randomizes memory layout.

#### DEP / NX
- Prevents execution from data memory regions.

---

## Race Conditions

### TOCTOU
(Time Of Check To Time Of Use)

#### Scenario

1. Permission check passes.
2. Context switch occurs.
3. Target file is replaced.
4. Operation proceeds on unintended target.

---

## Command Injection

### Cause

User input is passed directly to shell commands.

Example:

```bash
rm $filename
```

Malicious input:

```text
file.txt; another_command
```

---

## Privilege Escalation

### Goal
Gain higher privileges (often root).

### Types

#### Vertical Escalation
- User → Administrator / Root

#### Software Bugs
- Buffer overflows
- Logic flaws

#### Kernel Exploits
- Direct attacks against OS kernel.

### Weak Link

Third-party drivers often run with full privileges.

---

## Rootkits

### Purpose

- Hide malware presence.
- Maintain persistence.

### Techniques

- System call interception.
- Replacing system tools.
- Hiding files and processes.

---

## Zero-Day Vulnerabilities

### Definition

A vulnerability known to attackers but not yet fixed by the vendor.

### Defense

Defense in Depth:

- Firewalls
- Access controls
- Monitoring
- Segmentation

---

# Commands for Sysadmins

## Common Administrative Operations

| Action | Linux | Windows |
|----------|----------|----------|
| Run as Administrator | `sudo command` | RunAs / Admin Terminal |
| Change Permissions | `chmod` | `icacls` |
| View Permissions | `ls -l` | `Get-Acl` / `icacls` |
| Change Ownership | `chown` | `takeown` |
| Change Password | `passwd` | `Set-LocalUser` |

---

## Linux Permissions Model

### Entities

- User
- Group
- Others

### Permissions

- Read (r)
- Write (w)
- Execute (x)

Example:

```text
rwxr-xr-x
```

### ACLs

Additional permissions:

```bash
setfacl
getfacl
```

---

## SUID (Set User ID)

### Purpose

Allows execution with file owner's privileges.

### Example: passwd

Problem:
- Users cannot modify `/etc/shadow`.

Solution:
- `passwd` runs with root privileges using SUID.

Set SUID:

```bash
chmod u+s file
```

Indicator:

```text
-rwsr-xr-x
```

### Risk

If an SUID program contains a vulnerability, attackers may gain root access.

Find SUID binaries:

```bash
find / -perm -4000
```

---

## sudo Delegation

View permissions:

```bash
sudo -l
```

Important:
- Permission is granted to programs.
- Allowed programs may still provide paths to privilege escalation.

---

## Process Management

### Linux

```bash
ps aux
top
htop
kill -9 PID
```

### Windows PowerShell

```powershell
Get-Process
Stop-Process -Id PID
```

---

## Scheduling Jobs

### cron

Edit jobs:

```bash
crontab -e
```

List jobs:

```bash
crontab -l
```

### System Locations

```text
/etc/crontab
/etc/cron.d/
/etc/cron.daily/
```

### systemd

Uses:

```text
.timer units
```

### Windows

Task Scheduler:

```powershell
schtasks
```

Example cron entry:

```text
30 3 * * * root /usr/local/bin/backup.sh
```

Runs:
- At 03:30
- Every day
- As root