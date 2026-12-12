Table of Contents
| Chapter |
| :--- |
| [Introduction](#introduction) |
| [Virtualization](#virtualization) |
| [CLI](#cli) |
| [OS](#os) |
| [Cryptography](#cryptography) |
| [OSINT/OPSEC & Computer Networks](#osintopsec--computer-networks) |
| [Networks](#networks) |
| [Web Security](#web-security) |
| [AI Security](#ai-security) |
| [Binary Exploitation](#binary-exploitation) |
| [Defense](#defense) |
| [Threat Modelling](#threat-modelling) |
| [AI Agents](#ai-agents) |
| [Phishing](#phishing) |

# Introduction
**Summary**
...

---

## Concepts
### Concept: Attack Surface
#### Why it matters?
It matters because it explains what area is vulnerable and gives an idea of how to defend against it: 
* **Digital Surface (Software & Network)**
* **Physical Surface (Hardware & Access)**
* **Human Surface (People & Procedure)**

#### Example
An order page that serves any customer's order by it's ID to anyone who asks (Digital attack Surface).

#### Related terms:
N/A

### Concept:
#### Why it matters?
#### Example
#### Related terms:

---

## Commands / Tools
| Command | Purpose | Important Flags | Example |
| --- | ---- | ---- | ---- |
|  |  |  |  |

---

## Vulnerability

### Worm

#### Category (OWASP/CWE/etc):
Malware.

#### What is it?
A malware virus that spreads itself to other computers, often by computer networks like on a Local Area Network.

#### How is it exploited?
Attacks abuse security failures on the target computer to access it, then uses the host to scan other computers on the network to spread itself.

#### Effect of exploitation
Causes harm to networks by consuming bandwidth and spreads viruses on hosts.

#### CIA Impact
* **Confidentiality**: Can steal sensitive information, credentials or files.
* **Integrity**: Can modify files, system settings, configurations or install malicious payloads that alter data.
* **Availability**: Worms often consume network bandwidth, CPU, memory or storage resources.

#### Mitigations
Worms often target vulnerabilities in OS, security updates with patches can prevent worms, but of course zero-day attacks are still a possibility.

#### Detection
Monitor unusual network traffic, abnormal system performance and log analysis.

#### Example Attack
Creeper (ARPANET Worm), Considered the first computer worm, ran on PDP-10 system using the TENEX operating system on the ARPaNET network and moved itself between connected computers printing a message "I am the creeper, catch me if you can!"

### Trojan

#### Category (OWASP/CWE/etc):
Malware.

#### What is it?
A type of malware virus where the attacker tricks you into installing or running a program that disguises itself as a legitimate, useful or harmless program.
Unlike the worm, the trojan does not self replicate, instead hope you open or download them first.

#### How is it exploited?
Attackers hide malicious malware inside innocent looking programs in hopes you download or "free" software to infect your computer.


#### Effect of exploitation
Trojans can include backdoors (gives attackers hidden remote control over your device).\
Key loggers (info-stealers), with the intention of stealing credentials, banking information.\
Can also be used to combine with ransomware by encrypting your files.

#### CIA Impact
* **Confidentiality**: Breaches confidentiality, as unauthorised malicious actors can grab hold of your data with backdoor access.
* **Integrity**: Can violate data integrity by altering files on your system.
* **Availability**: Can turn tour machine into a "zombie" machine to be used against other targets in a DDoS.

#### Mitigations
Never trust software that you don't know without reading about it and watch out for red-flags, i.e. antivirus all of a sudden switched off or firewall is now off.

#### Detection
Anti-virus scanners, they can perform signature based detection by comparing files against a database of known trojan code patterns (fingerprints).

#### Example Attack
The AIDS Trojan (1989) - Considered the first ransomware Trojan, was mailed on a floppy disk that was disguised as an educational database about HIV/AIDS, but once it was installed, it hid files and locked filenames, demanding a payment sent to a P.O. box in panama.

### Ransomware

#### Category (OWASP/CWE/etc):
Malware.

#### What is it?
Attackers get in through phishing emails, stolen remote-access credentials, unpatched software to gain access to your data and encrypt your information.\
After encrypting your information, they will black-mail their target into giving payment in order to de-crypt your data back.

#### How is it exploited?
By encrypting a targets data through backdoor / phishing / credential leaked methods and demanding payment to de-crypt the targets data.

#### Effect of exploitation
The target can no longer access their own data / information as it is now encrypted.\
The target is extorted into paying to gain access back to their data.

#### CIA Impact
* **Confidentiality**: Attackers now have access to the targets personal data.
* **Integrity**: Data has been tampered with in that it is now encrypted.
* **Availability**: You no longer have access to your own data.

#### Mitigations
Offline, immutable backups, follow the 3-2-1 backup rule (3 copies of data, 2 different media types, 1 stored offline / immutable) so malware can't alter or encrypt it.\
Keep operating systems updated and enforce MFA on all remote logins and email accounts.\
Never pay the attacker as it has no guarantee.\
Change your credentials.

#### Detection
Anti-virus scanners could detect file integrity if it has been tampered with, otherwise there is not much to do in order to detect it if the attacker has your credentials.

#### Example Attack
WannaCry (2017): Spread globally in hours using a Windows vulnerability, crippling hospitals, banks and telecom companies across over 150 countries.

### Persistance

#### Category (OWASP/CWE/etc):
Malware.

#### What is it?
It's not a standalone category of malware like a Trojan, but rather a core technique or behavior that malware uses to survive reboots, logout, or basic cleanup attempts.\

When Malware only runs in a device's temporary memory (RAM), restarting the computer wipes it clean, to keep long-term access (especially for spyware, backdoors) attackers build persistence into the system so the malware automatically relaunches every time the machine boots up or a user logs in.

#### How is it exploited?
On Windows, adding an entry to specific registry keys (```run``` or ```RunOnce```) or replacing a shortcut in the startup folder tells the OS to launch the malicious program at login.\
Attackers can also create automated Tasks and Cron Jobs that silently restart the malware on a timer, at boot.

#### Effect of exploitation
Makes it so that the user is not able to "simply" get rid of a malware via a simple system reboot or simple cleanup.

#### CIA Impact
* **Confidentiality**: 
* **Integrity**: 
* **Availability**:

#### Mitigations
Ensure that you don't trust everything that you download off the internet, same as applies to a Trojan, Worm, Ransomware or any type of malware.


#### Detection
Because persistence relies on leaving a "hook" inside the system, so the malware can restart, those same hooks are often what give attackers away during an investigation.\
Investigate Cron jobs, Startup folders, System services and Daemons to see if they have been tampered with to run the attackers program.

#### Example Attack


### Command and Control

#### Category (OWASP/CWE/etc):
Malware.

#### What is it?


#### How is it exploited?


#### Effect of exploitation


#### CIA Impact
* **Confidentiality**: 
* **Integrity**: 
* **Availability**:

#### Mitigations


#### Detection


#### Example Attack

---

## Attack Analysis
### Attack

#### Goal:

#### Surface

#### What does the attacker interact with?

#### CIA Property Targeted
* Confidentiality
* Integrity
* Availability

#### Typical Exploit Path
#### Indicators
#### Common Defenses

---

## Technology

### Name

#### Purpose

#### How it works (simple)

#### What it mitigates

#### What it does NOT mitigate

#### Security Concerns

#### Common Misconfigurations

#### Related Technologies

---

## Defense in Depth Analysis
| Layer | Control | Function | Principle |
| ---- | ---- | ---- | ---- |
| Physical |  | Prevent / Detect / Correct |  |
| Host |  | Prevent / Detect / Correct |  |
| Network |  | Prevent / Detect / Correct |  |
| Application |  | Prevent / Detect / Correct |  |
| Data |  | Prevent / Detect / Correct |  |
| Administrative |  | Prevent / Detect / Correct |  |

### Notes
Why multiple controls are needed:
...

---

## Design Principles
| Principle | Meaning | Example |
| ---- | ---- | ---- |
| Least Privilege |  |  |
| Fail Securely |  |  |
| Separation of Duties |  |  |
| Defense in Depth |  |  |
| Economy of Mechanism |  |  |
| Complete Mediation |  |  |
| Open Design |  |  |

---

## Risk Analysis
### Asset
..

### Threat
...

### Vulnerability
...

### Risk
Risk = Likelihood x Impact

### Likelihood Factors
...

### Impacts
...

### Rick Treatment
* | | Mitigate
* | | Avoid
* | | Accept
* | | Transfer

### Justification
...




