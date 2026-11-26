# Operating System Basics

## What is an Operating System?

### The Kernel
- Core component of the OS.
- Runs in **Kernel Mode (Privileged Mode)**.
- Has direct access to hardware and memory.
- Acts as a bridge between applications and hardware.

```
OS refers to several different things: usually a kernel: event driven program that lies in the kernel
Restricted mode: does not have direct access to the hardware, to access it needs to ask the kernel for permission
```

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

```
All operations run differently, for example you don't want a program that only works on a certain graphics card
this is why we need an abstraction
calling system calls like print() you are actually triggering a system call, which makes the operating system switch to kernel mode
```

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

```
Someone needs to decide who get's to use what resource and when, that is the operating system
Time multiplexing is deciding on what time which resource gets access to what
Space multiplexing decides which file, and what resources gets which space on the disk, how much RAM is allocated and so on
```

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

```
The operating system does process management: multiple processes running and it needs to ensure that everyone gets their turn basically
* what is the next program in the queue that gets to execute
```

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

```
You as the programmer or user don't have to worry about which process is running and who get's to run at what time, that's what the OS does for you -> this is virtual memory
This allows isolation: because each process has access to it's own virtual memory and they can't see each other
* They only see virtual addresses
* Processes have the illusion of having the whole physical memory, whereas it actually does not
None of the virtual addresses don't actually map to any physical RAM - Is this true?
```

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

```
Since I/O (input/output) is slow, you don't want to wait for that process to finish an hogging the CPU, as such the process is put into a "Waiting" state and another process gets access to the CPU
How does the OS know when an I/O process is ready?
* it uses interrupts, by sending an electrical signal saying "I'm ready now!"
The queue structure and implementation differs from each OS
```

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

```
Maping is required, because someone needs to map filenames to physical block addresses this is done by the OS
Consistency here is important: Don't want to lose disk space because you stopped mid write
```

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

```
Priviledged instructions only work in Ring 0 (kernel mode)
How do you swich from Kernel 0 to User mode 3?
* When you do a system call, you switch mode
* this is a context switch
* the context switch COSTS: hundreds of CPU cycles
* Do not read system files by bytes
* Do this instead in BLOCKS

Ring 1 and 2 are technically there, but it's not really worth going to those instead of from 0 to 3, because of the context switch it becomes too costly

Embedded CPUs don't have this context switching they all need to cooperate instead
```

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

```
UNIX:
EVERYTHING IS A FILE: good because it requires fewer system calls, open, read, write
* focus is on small modular tools
Monolithic kernel: it contains all the device drivers in the kernel, they live in the kernel and operate in the kernel
* cons:
* * if anything in the kernel has vulnerabilities EVERYTHING has a vulnerability
A linux distribution is MORE than the kernel, there is the user space, bash GNU 
* * GNU: GNU not unix
* * comes with tools and packages on top of the kernel

MacOs:
Darwin is the actual kernel (open source) the underlying OS is open source but the other stuff is built by apple

Windows:
Philosophy is different from UNIX, the api is a lot more messy when looking at the sys calls
Unix for example uses text files like for /etc/config
* in windows you have the registry which is a binary file
* if you cut the power mid write to the registry you are screwed
* There are backups and stuff, but clearly not perfect
There is no way to watch if someone edited the registry in windows
```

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

```
Gate keeping: If you have two users on a system, you don't want other uses to be able to read others files, controlled by the OS
How can it do gate keeping?
* It needs to check who is the user?
* are they allowed to perform the action?
* it does this via the sys calls
The OS needs to check permissions with EVERY sys call
```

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

```
If you run a program as a user YOU run the program, but how can the OS verify that it's YOU
To authenticate this, it does so by your SSH key, password, biometric and so on

Having the password stored by the OS is BAD
The OS should not know your password
* it's bad because a malicious actor could then grab it and pretend to be you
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

```
Every resources has permissions attached to it
MAC is basically the system deciding who has access to what
```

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


```
If things go wrong in the lead priviledge
where do you look and find out what is wrong?
* Check the logs, we need logs
* might contain which ip addresses did what and accesses x, y, z

UNIX:
Why is having a binary log good?
* hackers: first thing they would try to do after gaining access to your system, is to erase their trace
* so having the log binary means that it's a lot harder to modify it
--
Logs should not live on the same system that runs the service so that a user with root can't access them and change them

Typical things are logged, like which file was accesses and so on
This can be done by using hooks into the kernel to track system calls
* this needs to be configured very carefully and specifically because it otherwise logs almost everything
* Define a policy what to watch

Modified version of this is file integrity monitoring (FIM)
If an attacker would be able to change /bin/login (binary) which stores your login, they could run things like trojan horses
Defense: use a checksum of critical files and check for changes
* if none performed any action on the server and there is a change in the checksum, that's quite bad means a likely compromise
```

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

```
The OS kernel has access to everything, so if it's compromised everything is compromised
Out of bounds checks: when there is a buffer overflow and the memory leaks, this means that an attacker can access unintended memory
A good mitigation against this is to use ASLR which randomizes the memory layout so addresses are hard to guess
* by default these mitigations are ON
* but they CAN be turned off actually

User input isnt just what you type, it's also network packets and anything written by you or others
```

---

## Race Conditions

### TOCTOU
(Time Of Check To Time Of Use)

#### Scenario

1. Permission check passes.
2. Context switch occurs.
3. Target file is replaced.
4. Operation proceeds on unintended target.

```
During a context-switch an attacker could use the time window to swap a file like temp.txt with a link to a password file
the mitigation to this is to NOT allow this time gap for the swapping of files
```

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

```
Being careful with variables, like $filename, because an attacker could inject malicious things that are unintended as a code opposed to a file name, so to solve this use quotations "" AND the double dash -- to suppress flags and make sure that it only accepts files 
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

```
Vertical escalation: going from one account to another account with higher priviledges
```

---

## Rootkits

### Purpose

- Hide malware presence.
- Maintain persistence.

### Techniques

- System call interception.
- Replacing system tools.
- Hiding files and processes.

```
What is a rootkit?
* A malware that installs itself on a system PERMANENTLY
* in order to stay permanent it attempts to hide itself on the system
* the point: keep control over the machine used for bot nets to run a DDoS
```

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

```
What is zero-day vuln.
A vulnerability that could be exploited but hasn't been exploited yet (necessarily), there is no patch for the exploit yet, so it could be happening already
How do we defend against this?
* you can only hope that your other defenses can defend against this
```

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

```
POSIX is a standard for how things operate on the operating system, how does a file work and so on, whole bunch of rules on how things should work
Certain OS are POSIX compliant, makes it easier to write code that works for others
Windows is NOT POSIX compliant
Three categories with three permissions, 3 bits (9 bits total)
1. user
2. group
3. others

ACL means you can give groups their own access control groups, which means they are larger then the octal or symbolic form, so you can't simply ls -l to view the permissions like in the POSIX model

Directories have their own controls, so to give a user permission to create a file which doesn't exist, you need to give them access on the directory

Recall 9 bits - read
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

```
* executing programs, you execute as YOU
* problem, if you want to change your password, it is stored in an /etc/shadow file
* you don't other users to access the /etc/shadow
the SUID is a binary bit and when you run the password change you don't run as YOU, it instead just runs as ROOT
the "s" means set user ID
While it's running it runs as root, but when it's finished you run as the normal user
Problem: because it's run as root, if the binary is corrupted an attacker could use the fact that now he's root and cause damage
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

```
If you want to know what a certain user is able to do, you can run sudo -l
for me I get (ALL : ALL) ALL, means I have access to everything

Why is it bad that a user can have access to root for find?
you can use find to execute things like /bin/sh and then TADA you are running as ROOT, now you can run things as root without needing a password

Why is it bad running sudo VI /etc/.. some file?
Because it's way to powerful, the actual editing doesn't need root priviledges
```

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


```
30 3 * * * root
30 3 : is 03:30
root : user is run as root
```