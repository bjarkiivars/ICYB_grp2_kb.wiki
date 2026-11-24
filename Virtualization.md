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

## QUIZ
1. What is the fundamental concept of virtualisation?
* Creating a software-based, isolated computer system that runs on a physical machine.

2. Which of the following are primary benefits of using virtualisation over individual physical computers?
* a crach or compromise in one workload stays away from the others
* tenants who never meet each other can share one machine safely.
* uknown code can be run and thrown away without risking the host.

3. Which virtualisation method is characterised by the guest operating system being modified or having special drivers to communicate directly with the hypervisor for better performance?
* Paravirtualisation

4. Regarding OS-Level Virtualisation (Containerisation), which of the following statements are true? (Select all that apply)
* containers are fundamentally less isolated then traditional virtual machines due to a shared kernel.
* an image carries the application and its dependencies, so it runs the same on a laptop and on a server
* containers offer extremely lightweight and fast startup

5. What is "VM/Container Escape" in the context of virtualisation security?
* An attacker leaving a gues VM or container to control the host.

6. When comparing the inherent isolation mechanisms, which of the following typically offers the least level of isolation among the common virtualisation methods discussed?
* OS-Level Virtualisation (containerisation)

7. For OS-based virtualisation (containers), what is the primary purpose of "orchestration"?
* To automate deploying, scaling and networking containers across hosts.

8. In a multi-tenant cloud environment, what is the primary concern with side-channel attacks in virtualisation?
* a malicious VM inferring a neighbour's data from shared caches and timing.

9. What is the main security risk associated with using untrusted or vulnerable container images from public repositories?
* They may carry malware, unpatched flaws or bad configuration onto the host.

10. Which of the following are crucial mitigation strategies for enhancing virtualisation security? (Select all that apply)
* Regularly patching hypervisors, hosts, and guests.
* Implementing strong access control for management interfaces
* Segmenting management networks from guest networks.

### SEED:
db90920a8cb5bc88

## From AI - Launching QEMU
qemu-system-x86_64 \
  -cpu max \
  -m 2048 \
  -smp 2 \
  -vga virtio \
  -drive file=lab2-db90920a8cb5bc88.qcow2,format=qcow2,if=virtio \
  -nic user,model=virtio-net-pci,hostfwd=tcp::2222-:22

**Important**: Use the if=virtio flag
* -m 2048: Allocates 2 GB of RAM (increase to 4096 if needed).
* -smp 2: Gives the VM 2 virtual CPU cores so x86_64 emulation feels snappier.
* -drive file=...,format=qcow2: Attaches your disk image directly. (Add ,snapshot=on if you want to test changes without saving them to the file.)
* -nic user,model=virtio-net-pci,hostfwd=tcp::2222-:22: Connects the VM to the internet and forwards port 2222 on your Mac to SSH port 22 inside the VM—meaning you can open another Mac terminal tab and run ssh -p 2222 user@localhost or transfer files with scp -P 2222.


**Helpful Tip Before Running**
Make sure the VM is powered off in UTM if you ever point QEMU at the same file copy—running two hypervisors on the exact same .qcow2 file simultaneously will corrupt the filesystem.
If you run into a kernel panic, blank console in -nographic mode, or disk interface issue, share the error output and I can adjust the storage controller (virtio vs ide) or serial flags for your specific lab image.

**File from UTM was stored**
~/Library/Containers/com.utmapp.UTM/Data/Documents/
This is separate from the original .qcow2


Potentially be able to ssh into the file:
ssh -p 2222 <username>@localhost

**Power off**
1. press: Ctrl + Alt + 2
2. type: system_powerdown

