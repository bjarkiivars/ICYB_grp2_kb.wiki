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