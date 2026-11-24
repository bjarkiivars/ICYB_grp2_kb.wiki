# Week 1 - What is cybersecurity
Goal: not to learn how to become a hacker, but a computer professional / programmer, learn how to defend against cyberflaws / hacks and learn from common mistakes.
What is Cyber Security

Exam: Asks about information we do during the assignments and lectures.

## The problem: Attack surface (All things that could potentially be attacked)
"Sum of all potential vulnerabilities in a system where an attacker could try to subvert the intended purpose of the system and organisation or person using it"

Things that need to work:
* You have things that need to be private
* Things that need to work all the time

Can be split into:
**1. Digital surface (Software & Networks)**
* Public facing websites / APIs
* open network ports
* unpatched OS vulnerabilities
* libraries
* etc..
* software could have something in it that you are running

**2. Physical surface**
* the actual laptop
* USB drives 
* IOT devices
* open ports -> Where people can plug into ethernet ports and access a network (bad)
* essentially where someone can physically access digital information

**3. Human surface**
* Phising
* weak passwords
* bribed into doing things
-> people have access to stuff, if you can get to people you can get stuff

## History: What attacks are there
**Creeper on the arpanet**
* Happened in 1971
* Program that jumps from one machine to another
* if it's on the machine it prints out a certain message
* goal of this: To prove that it was possible
* first virus scanner was also made from this

**North Korea trains first: "Cyber-warriors"**
Happened in 1986
Why would Korea want to hack into things?
* Stealing money for example
* cyber warefare

**Morris worm brings down 6,000+ iternet computers**
Problem they took down computers because they did too much repetition

**10 million citibank**
Broken into bank system

**Windows 98: Emails taken down**

**30 lines of code destroyed a power generator**
Could take down the power supply for a whole nation
Was actually used by Russians to take down Ukranian power grid
Access through physical systems through computers

**Mirai botnet 2016**
Scanned for IOT devices, using factory-default credentials
Routers have default passwords, if you don't change it, well.. you have the same username and pw: easy to hack
In a matter of days it got into 100s of devices
Whoever controlled the devices, they used them as botnets to DDoS attack (sending network packets)
* overwhelm whoever is listening

## Malware Mechanism
* Worm : self replicating - propagating: installs itself on regions and replicates
* Trojan : hides inside legitimate pieces of software contains something malicious inside
* ransomeware : encrypts data and demands payment
* persistance : not just the software runs on the machine, but survives a reboot
-> Goal: control a lot of machines, important that the control persists through reboots
* command and control : have remote control over the computer or software

* How do we detect malware?
How does a virus scanner work?
* Most anti virus tools:
** use signatures
** compares files to known malware files
** signature computed on the file
** only finds known malware, not new things!
** also observes behavior of software, if the software is sending IP addresses or something odd


## Cyber Defence
What is cyber defence?
"acting in anticipation to oppose an attack through cyber and cognitive domains"
Be proactive in defence not reactive, act before!
What is the cyber domain?
* Securing the infrastructure beforehand

* Anticipation: identify vulnerabilities, monitor threat intelligence
* Cyber Domain: secure technical infrastructure using threat-hunting, deception, honeypots..
* honeypots: having something enticing on a virtual machine or something, lure the attacked and catch them
* cognitive domain: protect human decision-making from social engineering
** provide training to employees for awareness

**What we are defending against?**
Attacks might want to:
* read data
* modify data
* inject data
* control data
we want to protect:
information:
* trade secrets
* medical information
* records
Games:
* Free play
* cheating etc..
Money:
* Banks

Old idea: use a firewall to protect against these attacks
**But this doesn't work**: our information is everywhere, cloud etc..

**Computer security involves..**
* Prevent what you can
* detecting what you cannot prevent: eventually someone will get through, what then: Want to detect beforehand what can happen
* respond: containing and recovering: wiping a system and recovering
* Part of the defence: Having a backup

In the past we relied on civil engineers to build bridges that don't fall down,
likewise we are expected to build computer systems that can be relied on.

## The CIA triad
* confidentiality: prevent unauthorised discolsure
* integrity: prevent unauthorised modification
* availability: keeping systems and data usable when needed

**Design principles**
* **Least privilege**: give each user or process only the access it needs, for only as long as it needs it
* **fail-safe defaults**: deny by default, only allow what is specifically required
* if you miss something in the whitelist, users complain, if a hacker misses something in the blacklist they won't complain
* **Defense in depth**

## Categories of computer security threats
* unauth access
* unauth modification
* unauth disclose
* denial of authorized access
* forgery
* repudiation - where the integrity of an asset can be dispute
* spoofing - masquerading as a legitimate entity

**Other forms of attacks**
* Denial of service
* modify information
* physical destruction: Stuxnet
* infrastruct attacks: e.g. power station control points
* ransonmware
* masquerade as victim - credit card fraud etc
* Add files: Why is this bad? -> Poison web cache, they give wrong information from a cache - redirect to a wrong web page
* corporate espionage
* information warfare

## Attack surface Reduction
* **Goal**: reduce potential for attacks
* **rational**: makes monitoring and defense easier
Segment the network into pieces, makes it harder for the attacker to reach information
**Examples**:
* eliminate unused assets
* training

## computer security evolution
* Prevent attacks
* testing: test cases where the user provides information that the user won't react to and the system won't react to
* manufacturers: offer small sum of money to copy hackers to provide information on what they found and learn about bugs
* Nation States: whole market for people paying money to buy attacks for future use (zero-day bugs)
* consequence was..
* ..market based pricing providing a guide to relative security

## CVE: Common vulnerabilities and exporsure
* different DBs with different jobs: https://www.cve.org , https://www.exploit-db.com
* CVE indexes publicly disclosed vulnerabilities
* Records = affected product, version, what is broken
* CVSS gives a severity rating (0 - 10)
* Severity is not necessarily your risk: check whether you run the affected version and where it is exposed.


***

## Lab 1: CHeck software/firmaware of your own system
* Find installed software and see whether you are vulnerable (find CVEs, match against your system)
* Report (PDT from LaTeX) will be graded on content and style
* use the template
* use proper citations
* use proper formatting
* the template has examples

## Further studies
* investigate the following cybersecurity cases and analyze:
1. the attack vector / methodology
2. impact of the incident
3. the vulnerabilities exploited

Give a small break down:
* Morris Worm (1988)
* Citibank Heist (1994)
* Melissa Email Worm (1999)
* Operation Olympic Games (2009)
* Ukrainian Power Grid Hack (2015)
* WannaCry Ransomware Attack (2017)

***

# Week 1 - Virtualization

## What is Virtualization
”Virtualization is a series of technologies that allows dividing of physical computing resources into a series of virtual machines, operating systems, processes or containers.”
[Virtualization](url)

**Key Idea**: Abstracting physical resources, allowing
them to be shared or replicated in software.

**Analogy**: Large apartment building (physical
server) with many individual apartments (virtual
machines), each with its own utilities and
inhabitants, but sharing the same underlying
structure.
-> You better be separated from other virtual machines, to avoid malicious actors on a server.

### Why virtualize?
* **Isolation:** Keeps threats and crashes contained.
* **Sandboxing:** Safely test unknown code/files.
* **Multi-tenancy:** Separates strangers on shared hardware.
* Resource Utilization, Cost Savings, Flexibility & Agility

## Terminology

### Who's who in the Virtual World?
**Host Machine/OS**:
* The physical machine the hypervisor runs on. (Physical machine the VMs run on).
* Any operating system installed directly on it.

**Guest Machine/OS (Virtual Machine, VM)**:
* An isolated computer system running on the host. -> all have their own virtual CPU, virtual RAM
* Has its own virtual CPU, RAM, disk, network and OS.

**Hypervisor (Virtual Machine Monitor, VMM):**
* The software layer that creates, runs, and manages virtual machines.
* Acts as a mediator between the virtual machines and the physical hardware.

**Orchestration (Orchestrator):** (For larger deployments)
* Automates deploying, scaling and networking containers.
* Does it across many hosts, e.g. Kubernetes
-> if doing this at scale, need automated processes for scaling and moving.

### Types of hypervisors
**Type 1 Hypervisor (Bare-Metal Hypervisor):**
* Runs directly on the host hardware, without an underlying operating system.
* **Examples**: VMware ESXi, Microsoft Hyper-V, Citrix XenServer, (KVM)

**Type 2 Hypervisor (Hosted Hypervisor):**
* Runs as an application on top of a conventional host operating system.
* **Examples**: Oracle VirtualBox, VMware Workstation, (KVM)
-> Runs alongside other hypervisors you have installed

**Why choose Type 1 or 2?**
* Type 2 is more flexible, you can still keep your operating system, good for personal use
* Type 1 (more efficient) is something you would use if the purpose of the server is purely to use VMs, then you don't have an underlying OS.
-> Type 1 is potentially more secure, the attack surface is smaller because we don't have an underlying OS with potential weaknesses

## Virtualization Methods
**Full Virtualization:** 
Hypervisor fully simulates hardware, guest OS runs unmodified.

**Hardware-Assisted Virtualization: **
Leverages special CPU instructions (Intel VT-x, AMD-V) to accelerate virtualization.
-> Means the hypervisors has less to do, because some of the instructions are working on the CPU

**Paravirtualization: **
Guest OS is modified/aware it is virtualized, communicates directly with hypervisor.
-> Guest operating system runs in the virtual machine, instead of the host in which the virtual machines are running on.
-> think of my Virtualbox, linux is the guest

**OS-Level Virtualization (Containerization):**
Shares the host OS kernel but isolates applications in ”containers.”
-> Uses the same kernel as the host, uses the same view, but gets different filesystem and different uses

**Emulation:** 
Simulates an entire hardware platform, often for different CPU architectures.

### Full Virtualization
**How it Works:** 
Hypervisor simulates all hardware components for the guest OS. The guest OS runs unmodified, believing it has direct access to physical hardware.
-> typically done nowadays with hardware assisted hardware(?)

**Hardware-Assisted Virtualization (e.g., Intel VT-x, AMD-V):** 
Modern CPUs include features that offload much of the virtualization burden from the hypervisor, significantly improving performance.

**Cons:**
* Higher overhead without hardware assistance
* Resource-intensive (CPU, RAM) compared to lighter methods
-> bit harder to share things to some extent

### Para virtualization / Hybrid Virtualization
**How it Works:** 
The guest operating system is modified (or uses special drivers) to be ”aware” it’s running in a virtualized environment. It makes special ”hypercalls” to the hypervisor instead of directly issuing hardware instructions.
-> not typically done nowadays

**Key Idea:** 
Guest OS and hypervisor cooperate to achieve better performance.

**Cons: **
Requires modification or special drivers for the guest OS kernel, reducing compatibility. 
Superseded by hardware-assisted full virtualization

### OS-Level Virtualization (Containers)
**How it Works:** 
Shared Kernel, Isolated User Space

**Key Idea:** 
Focus on isolating applications and their dependencies, not entire operating systems.

**Why it is used:** 
Starts in milliseconds, images can be moved between machines.

**Examples:** 
Docker, Podman, LXC, Apple Container, WSL Containers
-> Windows subsystems is a container actually!

**Cons:**
* Less isolation than VMs: Shared kernel is a single point of failure/vulnerability.
* All containers must run on the same host OS kernel (e.g., Linux containers on Linux only).

### Emulation
**How it Works:** 
Completely simulates the hardware and instruction set of a different system. The guest code is translated on the fly to run on the host’s
native architecture.

**Key Idea:** 
Allows software designed for one type of hardware to run on entirely different hardware.

**Cons:**
Very high performance overhead due to constant instruction translation.

## Security Issues

### Virtualization: A new layer of risk
* Virtualization abstracts physical hardware, but introduces new attack vectors.
* Multiple workloads (VMs/containers) share a single physical host.
* A security breach can have a wider impact than on isolated physical machines.
-> If a VM does something malicious they can get access to the host and all of the guests running on it
-> This is wider opposed to running them on a physical machine
* Understanding these risks is crucial for secure infrastructure.

### Security Challenges inside a guest

VM/Container Escape: out of the guest, onto the host.
* **CVE-2024-21626 (runc):**
* a leaked descriptor exposed the host filesystem.

**Hypervisor Vulnerabilities:**
one flaw in the shared layer affects every guest.
* **XSA-523:**
* a guest could read and write other domains’ memory, Dom0 (HOST) included.
-> Why is this bad: Other users could read other users passwords, access tokens

**Resource Exhaustion:** 
One guest consuming all resources, that should be shared.
* **XSA-509:**
* guest can cause a memory leak in the hypervisor, possibly leading to DoS of the entire host.

### Virtualization security challenges: Outside a Guest

**Management Plane:** the console already is the host.
* **CVE-2023-34048:**
* vCenter out-of-bounds write, network-reachable, CISA-listed.
* **CVE-2024-37085:**
* ESXi trusted an AD group, so AD access became host access.

**Insecure Images and Templates:** compromised on deployment, by what the base carried.
* **CVE-2024-3094:**
* the xz backdoor rode in on the upstream tarball; nothing to scan for.
-> xz, there is a backdoor in a compression utility (actually used by ssh): allowed users to access ssh servers without credentials
-> Having access to the same kernel can lead to bad things
-> Point of having VMs is so that code we don't trust can run on a different kernel.

### Side channels, nothing has to break
-> side channel attacks
-> cpu is shared between guests, so we share the cache in memory and the processes, if the hypervisor isn't careful in selecting who has access to the CPU, this means that the wrong guest could have access to the wrong process

**The isolation is logical;** 
the hardware is shared. Caches, branch predictors, vector units and memory controllers are physical (and shared).
-> vector units may have things from different guests for example

**Measure the shared part, infer the neighbour:**
which pages it touched, what it computed. Nothing is overwritten — no bug, no crash, no log entry.

**The cloud is the bad case:**
the neighbour is whoever the scheduler picked, and you can neither audit nor avoid them.

### Side Channels: What has been found
* **On the CPU:**
* CVE-2022-40982 (Downfall) recovers data of other users sharing the CPU, through the vector units.

* **On the GPU:** 
* CVE-2023-4969 (LeftoverLocals) lets one GPU kernel read another’s local memory, ”even from another user or app”.

* **In the hypervisor:**
* CVE-2015-2877 — deduplicated pages leak a neighbour’s address layout, and the only fix is to stop deduplicating.
-> Memory has a flag, with two guests: when one guest writes into memory because they are on the same memory, our memory creates a duplicate so it doesn't affect the other guests, what we can do, **this takes a long time to do**, this can actually tell us when a guest has made a change to memory because we can measure the time.
-> This is an optimization, can be turned off?

* **The cost lands on the provider:** 
* deduplication off, SMT off or partitioned, no sharing of accelerators — none of it free

### Security Method
1. Physical machine: total isolation, expensive
2. Type 1, bare metal: one bug in the small hypervisor between guests reacher every VM.
3. Type 2, hosted: the host OS is in the path: its bugs are the guests' bugs!
4. containers: one kernel is shared, so a kernel exploit crosses every container; the orchestrator is a high-value target
? Emulation: strong isolation from host, but typically not built with security in mind.
-> emulation: not really featured in class. : NOT built for security, different purpose.

### Mitigating Virtualization Security Risks
-> KEEP SOFTWARE UP TO DATE, patch management
* patch management: keep hypervisors, hosts, guests and containers updated
* secure configuration:
* apply principle of least priviledge
* disable unused features/ports
* enforce strong access controls

* network segmentation
* secure image/template Management
* monitoring & logging
* guest hardening
* Hypervisor/host hardening

## Running a Guest

### What a guest VM is made of
* Disk image: needs a virtual hard drive, the guests partition and filesystems
* config: vCPUS, RAM size, devices, MAC address
* firmware state: UEFI variables and boot order
* memory state: present only while the guest is paused or saved

### The disk is a file
* a disk is blocks; partitions; each with a filesystem.
* A disk image is those blocks in one file, inside a wrapper of its choice: raw, qcow2, vmdk, vdi.
* Different hypervisors use different formats
* use e.g., `qemu-img convert -f vmdk -0 qcow2 disk.vmdk disk.qcow2` to convert
* sparse files: a 20 GB disk can take 2gb

### Snapshots
* Disk snapshot: the old blocks are kept and new writes go to a delta
* memory snapshot (saved state): RAM and device state, so resume is instant and exactly where it stapped.
* crash-consistent: a snapshot of a running guest is a power-cut image unless the guest is told to flush first.
* restore is rollback: it undoes, it does not repair.
* not a backup: it sits on the same disk as the guest and shares its curroption.

### Where is the Guest's memory ls
* Running: ram and or file on the host, owned by the supervisor
* Paused or saved: inside the saved-state file on the host
* host swap: the host can page those pages out, so part of the guest's RAM can be in the swap file on the hpst.
* Guest swap: inside the guest's own disk image.
* Either way the memory can be raed from outside the guest, by whoever owns the hypervisor.
-> memory inside the guest is not safe from the host
-> host has access to the guest's memory! USEFUL FOR LAB

**HYPERVISOR: Like virtualbox!**

### What is a container?
"A process on the host's kernel with specific (restricted) "view" of the World"
* FIlesystem: the image, a writeable layer, mapped folders from the host
* NEtwork: Virtual network interfaces, IP addresses, ports
* Users: user and group id, process in the container might believe it is root
* Control groups (groups): resource limits (CPU and memory)

**Running a container example**
`# Run an interactive container with a custom name`
`podman run -it --name demo -app \`
`# Mount host folder into container`
`--volume ./ data :/ app/data:Z \`
`# Attach to custom network and assign a static`
`internal IP`
`--network my -net --ip 10.89.0.42 \`
`# Forward host port 8080 to container port 80`
`--publish 8080:80 \`
`# Run as UID/GID 1001`
`--user 1001:1001 \`
`# Enforce cgroup resource limits`
`--memory 256m --cpus 0.5 \`
`# Base container image and shell command to execute`
`docker .io/ library /alpine:latest sh`
-> podman run -it alpine:latest sh

## Lab 2 - Virtual Machine
Download a VM image and run a VM.
Convert the supplied image if your hypervisor
wants another format.
Capture a flag hidden in the VM.
The flag is in the running VM’s memory, not on its
disk – you acquire it from the host.
Text in a memory image is not indexed: strings
mem.dump | grep -i ... is the short way in.
Second part, for everyone: an SSH key pair you
keep all term — next slide.

## Lab 2 - SSH and key pairs
**SSH** gives you a shell – a prompt where you type
commands – on a remote machine, over an
encrypted channel.

**Why not a password?** A shared secret requires a
secure channel to set up in the first place.

**The pair:** a public half (the .pub file) that you hand
out, and a private half that never leaves your
computer.

**How the gate checks you:** it sends a challenge,
only your private half can answer it, and it checks
that answer against the public half it holds.

**The link between the halves** is the cryptography
lecture’s mathematics; the lab brief has the steps

1-11 m110
12-... other room
