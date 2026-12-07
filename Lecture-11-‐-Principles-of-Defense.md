**Focus** of this lecture:
* How to defend a system and ourselves.

### Defender's dilemma

```
The asymmetry of cyber warfare
Defenders must be right 100% of the time.
Attackers only need to be right once.
```

The honest version: attackers need only one _path_, not one success\
which is what the layers are for.

* **The Goal: the CIA triad**
* **Confidentiality**: only authorized access.
* **Integrity**: Data is untrustworthy and unaltered.
* **Availability**: Systems work when needed.

## Security vs. Usability Trade-off

* The most secure computer is unplugged, buried in concrete, and guarded by sharks.
* **problem**: it is useless.
* If users are blocked, they _will_ find a way to bypass the blocks if they are not psychologically acceptable.

```
Principle
Security measures must be psychologically acceptable.
If security is too hard, users will bypass it.
```

### Understanding Risk

* What is risk?
* * It's always likelihood * impact
* * likelihood = Threat * Vulnerability

* **Threat**: Who attacks?
* * is it a script kiddie, a nation state or the employee already sitting inside?
* **Vulnerability**: What are the weaknesses we have, how easy can they be used?
* **Cost/Impact**: What do we lose? Data, fines, reputation?

* Risk management is about thinking about understanding the risk and how we can lower the risk
* * by doing this, we also lower the cost / impact by how much we would lose if we would be attacked
* * We can lower a risk by looking at the impact / what is affected, how much is affected, how much money do I need to spend to replace it?


### Strategies for Handling Risk

Mitigation is not the only option when facing a risk:

* **Mitigate/Reduce**: Reduce likelihood or impact to an acceptable level
* **Avoid**: Discontinue the risky activity (e.g. "We will not store credit card numbers").
* * use another payment provider for example.
* **Accept**: May be more expensive to fix the issue than getting the impact.
* * if fixing costs more than the impact of the attack, then it's not worth fixing, have an insurance or cloud provider.

### Cost-Benefit Analysis

```
Example
You do not buy a 50$ lock to protect a 10$ bicyle.
```

---

## Core Design Principles

### Core Design principles

```
Least Priviledge
Every program and user should operate using the least amount of privilege necessary to complete the job
Example: Do not run your webserver as root
```

```
Fail-Safe Defaults
Access decisions should be based on permission rather than exclusion. Default to "Deny".
Example: Firewalls should block all traffic by default.
```
* List what users should be _allowed_ to do rather than just listing what they can't.
* * If you miss something they are allowed to do, they will complain, if you miss something they are not allowed to do, it won't affect the employees.
* * By doing things we affect likelihood (CIA Triad).

* **Economy of Mechanism**: Keep the design simple; complexity hides vulnerabilities.
* **Complete Mediation**: Every access must be checked against the access control database (even in the internal network). NO caching permissions blindly.
* * Why is it good to check access every time? Because things change, attackers could be acting as someone else.
* **Open Design**: Security should not depend on the secrecy of the implementation. Avoid: Security by obscurity.
* * Where is this important/why?
* * * Why is it good to have information / resources widely available?
* * * Because if things are hidden, attackers can always find a way to find them, but if they are public vulnerabilities can be easier to find and fix in the long run.

---

## Defense in-depth

### The layered approach (The onion)

Keep the defense layered, if one layer fails the next much catch the threat.\
For example:
1. **Physical**: Locks, cameras, guards.
2. **Technical: perimiter/Network** (Firewalls, DMZ, VPN, intrusion detection), **host/endpoint** (antivirus, monitoring), **application** (input validation, secure code), **Data** (authorization, encryption at rest/transit, hashing backups).
3. **Administrative: People** (MFA, password policies, training), **Technology** (patch management, risk assessment), **Operations** (principle of least priviledge).
* * Principle of least priviledge: give people only the access they need and make sure to always re-check this as this can change over time.

### Controls by function

* **Preventative**: stop the attack happening, a firewall, a patch.
* **Detective**: Notice it happening: an IDS, a log someone reads.
** **Corrective**: recover afterwards.

### Storing passwords

**The question** if the database leaks tonight, what does that cost us?
* **Store**: a slow, salted hash -- Argon2id, bcrypt, scrypt.
* * Second layer of defense, storing password in a hash rather than in plain text.
* * Why use a slow hashing algorithm? We need to be able to slow down attackers, so we can react an time and tell everyone to change their passwords.
* **Never**: MD5, SHA-1, bare SHA-256, or anything reversible.

### Patching is a Process

* This isn't something that should be done once.
* Vulnerabilities appear when someone doesn't patch and keep their system up-to-date.
* **Important**: Keep an inventory of what needs to be patched.
* **rank by exposure**: to chose what needs to be patched first, not by scoring but where is the system in my infrastructure, is it exposed to the outside?
* **test on a copy - then roll out**: If this is a production system that other people are using, you can't just install the latest update, there are new bugs and exploits available, so there is a risk to rolling to a new system.
* * as such, we test first before we update the live system.
* * for example, auto-update: not always the best idea.
* **Exceptions to the schedule are approved and expire**: document _why_ you didn't update to the latest system

---

## Standards, frameworks, checklists

### On the importance of Checklists

* Checklists fossilize procedures
* * Set expected procedure and outcome
* * can/should be audited
* Allow training and practice
* * critical when dealing with "real-time" situations
* * when the incident is started need to react quickly

### Key frameworks & standards

Use established blueprints.\
**Management & Process (organization)**.\
* * ISO/IEC 27000 Series: International standard.
* * NIST CSF: USA standard

**Technical implementation (developer/Ops)**:
* **CIS Controls**
* **OWASP**

### EU Regulations
These apply in Iceland because of the EEA membership.\
* **GDPR**: stringent rules on privacy, consent and heavy fines for data breaches.
* **NIS2 Directive**: Information security directive, for essential entities (companies, things operating in these sectors that are important for society: health and so on).
* **Cyber Resilience Act (CRA)**: Mandatory security requirements for products with digital elements to be sold in EU market.
* **Digital Operational Resilience Act (DORA)**: IT security resilience regulation for financial sectors

* These depend on the sector that you are working in

---

## Incident response & recovery
```
What IF something happened? You are attacked, then what?
```

### Response: Assume you have already been breached
* Have a plan in place: By not having a plan, you will be lost if you don't.
* **incident Response Plan (IRP)**: The "Fire Drill" Who do you call? What do you turn off.
* **Chain of custody**: Preserving evidence for legal action. Don't just reboot the server!
* **Logs leave the host**: as they are written= shipped, append-only
* **Who may write to the log store?** Assume nobody, then make it true.


### During an attack
* Think about the evidence: fix the attack surface as soon as possible otherwise the attack can be replayed.

### Availability and Recovery

**Availability** is the goal an attacker can take away without reading anything.
* **Taken down by**: floods, resource exhaustion, a dependency failing.
* **Kept up by**: Rate limits, spare capacity, redundancy, failover.
* * Rate limit: limiting the amount of attempts for a password, because every attempt takes time, can be used for many things, like server requests

**When it is down anyway, two numbers decide what you built:**
* **Recovery Point Objective (RPO)**: How much data may we lose? (How often to back up)?
* **Recovery Time Objective (RTO)**: How long may we be down (how quick to restore)?
* * Important to think about: How many times do we create backups, how quickly can we actually restore and how much does it cost.

### Resilience: The 3-2-1 Backup Rule
* 3 copies of data
* 2 different media types
* 1 Copy should be ~~offsite~~, but teacher argues that should be **offline** not offsite.
* * Why offline instead of offsite?: If you have a backup offsite, what is the first thing and attacker could do? They could try to destroy your backup, so the backup needs to be in a state where they can't be altered and reachable for the attacker.

* Backups need to be tested
* Backups should not be deleted or altered even by an administrator.

---

## CTFs and Bug Bounties

### What is a CTF?
***Capture the flag (CTF)** compeitions and cybersecurity exercises where participants solve challenges to find a hidden string of text, known as the "flag".\

### Bug Bounties and Disclosure
* Essentially crowd sources security findings
* You find vulnerabilities, repeat it for entities and they pay you for it
* Icelandic company: Defend Iceland, find vulnerabilities in a specific way and tell the company -> get paid.
* **Tell the owner first*: be careful, they might assume that you have abused the vulnerability and they could _sue_ you. Talk to the vendor or CERT-IS if you can't find them.
* **Give a deadline**, then publish 90 days in the norm
* **Never sell it**. A buyer who wants it kept quiet is the black market.

### CRITICAL: The Rules of Engagement
* **In a CTF**: You have implied permission to break specific assets
* **In Bug Bounties**: You must read the **Policy Page**.
* **Scope Constraints**:
* * Only test .. *.dev.example.com
* * do not perform anything that in the scope

### Legal Context: Europe & Iceland
**International: The budapest convention** - Foundational cybercrime treaty. Signed by the US, Iceland and EU members.\
**Iceland (Almenn hegningarlög 19/1940)**.\
**GDPR:** Hacking often involves personal data.\

### Modern Evolution: Zero Trust
**Zero Trust** "Never trust, always verify".
* No "inside" vs. "outside" the network, too much data and control flowing through inside to outside.
* every request made to a resource needs to be verified, authenticated and encrypted.
* passkeys vs. passcodes
* access should always be checked when accessing a resource.
* For example: A jump host to access an internal system is not Zero trust.
* Google shifted to Zero trust and many companies sell this to you in various forms, so you can have multiple systems set up in different places, telling a particular location what resources they can access and what they can check.

### Stay informed
**Advisories and news**:
* cert.is (Iceland)
* cisa.gov/news-events/cybersecurity-advisories
**What you run** - Subscribe before you need it.\
**What leaked** - your accounts.\

---

## Summary
1. **mindset**: defense is difficult, use checklists!
2. **risk**: what is the cost and benefit of doing a certain thing?
3. **design**: Least Privilege, simplicity, open design
4. **Architecture**: Think as defense as layered defenses (defense in depth)
5. **Resilience**: Plan for failure! Defenses will eventually fail, need to have a plan on what and how to defend against an attack

---

## Quiz 11 - Principles of Defence

1. A company decides that the cost of upgrading a legacy server is too high compared to the value of the data it holds. They decide to leave it as-is and monitor it. Which Risk Management strategy is this?
```text
Risk Acceptance
```

2. The nightly backup job connects to the production database with an account that can read and change every table, although all it does is copy one of them. Which security principle does this violate?
```text
Least Privilege
```

3. A company's account provisioning gives every new employee an empty account, and each share they need is granted afterwards by their manager. Which principle is being applied?
```text
Fail-Safe Defaults
```

4. A file-integrity monitor reports that a system binary was modified at 03:00 by an account nobody recognises as active. What functional type of control is this?
```text
Detective
```

5. A password-reset form puts the new password into the URL, so it is written into the web server's access log, and the application then stores it in the database as plain text. Which layers of defence have failed? (Select all that apply)
```text
Data Security
Application Security
```

6. An attacker has dumped your user table, and the passwords in it were stored with a deliberately slow hash such as Argon2id. The database is already lost --- so what does the slow hash still buy you?
```text
Time: cracking is slow, and those days are the window to force resets
```

7. Which of the following are legally binding EU law, rather than voluntary frameworks? (Select all that apply)
```text
GDPR
CRA (Cyber Resilience Act)
NIS2 Directive
```
8. An intruder got into a server. Which arrangement leaves the logs usable as evidence?
```text
Shipped off the host as written, append-only, out of that admin's reach
```

9. A business determines that in the event of a database crash, they cannot afford to lose more than 15 minutes of data transactions. This metric is known as the:
```text
RPO (Recovery Point Objective)
```

10. Why is the "Castle and Moat" perimeter model considered outdated in favor of "Zero Trust"?
```text
Cloud and remote work leave no clear inside of the network.
```