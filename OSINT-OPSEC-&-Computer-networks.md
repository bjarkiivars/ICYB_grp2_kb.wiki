# What is OSINT?

## What is OSINT?
### Definition
**OSINT** = **O**pen **S**ource **Int**elligence.
The practice of collecting, analyzing and deciding on information that is **publicly available** -- sold for free -- and **legally accessible**.

**Key Distinction: OSINT vs. Classified Inelligence**
* Does not involve hacking, spying or stealing data
* Relies entirely on data found in the public domain.
* The information is out there; the skill lies in aggregating and analyzing it.”

## Data Vectors: Where does it come from?
**The internet (surface & deep web)**:
* Do a google search, web page and about employees, find out all of the information that you can about a company
* What do you find on linkedIn
* * Facebook for professionals, tools you have worked with, things you have done and so on
* * looking up system admins, this tells you the tools that they are using
* * then you look up vulnerabilities in the tools that you are using
* * this is aggregating the information
* can find information on Reddit, hacker news from these employees
* Check out their domain registrations (Whois data).

**Government & Public records**
* Court filings, property records, census data.
* FCC licenses, patent DBs
* Financial records, annual reports.

## Data Vectors: Publications
**Grey literature**:
* Technical reports, whitepapers, conferenceproceedings.
* CS relevance: metadata in PDFs, GitHub commit history.
**Mass media**: news broadcasts, print media, radio.

## Applications in Cybersecurity (Defensive)
| Red Team: Penetration Testing | Blue Team: Defense |
| -------- | ------- |
| **Reconnaissance Phase**: Gathering info before touching a server | Monitoring ”paste sites” (e.g., Pastebin) for leaked credentials |
| Mapping network infrastructure via public DNS records. | Tracking threat actors on dark web forums |
| Identifying employees for social engineering tests. | Scanning for accidental public code repository leaks |

* Red team: simulating an attack (penetration testing) simulating the attacker
* * they gather information, map the infrastructure, DNS records, domain names and IP addresses and identifying employees for social engineering (who do I need to befriend to gain access)

* Blue team: Defense side
* * Monitoring paste sites, that publish passwords and user logins and databases, hackers like to store information in anonymous places and dump piece of text there
* * can use this site to monitor yourself or your own company
* * Github repos could leak your credentials if they are included in there if the repos are public

## Applications in Other Sectors
Other sectors in cybersec use this like:
* Law Enforcement & Intelligence
* * counter-terrorism and tracking criminal networks without needing warrants for private data
* Business Intelligence
* * competitive analysis
* * Supply chain verification (supply chain: third party vendors)
* Journalism
* * Fact checking what you find on social media
* * Verifying war zone footage using satellite imagery and landmarks

## The ”Dark Side"
How malicious actors (Black Hats) utilize OSINT against
targets:

* **Target profiling**
* * Using linkedIn to identify SysAdmins and their tech stack (e.g. "Expert in AWS" implies the company uses AWS).
* **Social Engineering**
* * Crafting spear-phishing emails based on hobbies or recent events posted on social media
* **Doxing (doc dropping):**
* * Aggregating disparate data points to reveal a user's real-world identity and address
* * typically in order to intimidate, harass or endanger a traget by exposing their identity and address.


* **Phishing**: Impersonating a website or person to gain access to company information
* **Spear-phishing**: trying to focus on a single person, making it personal, makes the attack much more trustworthy from the targets side
* **Doxing**: How does a movement-profile tell you where a person lives and works?
* * imagine having access to someones coordinates, where they stay at night = likely where they live
* * where they spend 8 hours on weekdays? Where they work.
---

# Tools and Techniques

## Advanced Search Techniques (”Dorking”)
### Google Dorks (Search Operators)
```
Using commands to filter results for specific data types.
* site:linkedin.com_ "project manager" (Search only inside specific domains)
* filetype:pdf "confidential" (Find specific file types)
* intitle:"index of" (Find unprotected server directories)
```

* Google allows you to not just type in a sentence and get some bad AI answer, but it searches for specific data types
* can search for any specific sites, file types, websites with specific titles
* index of: directories, confidential PDFs

## Alternative Search Engines
* There are other search engines, not just google
* search engines are biased, you get millions of results from each search, but what does the search mean from each engine?
* try different search engines, some claim to not keep your search history unlike google

## Tools

* Accounts by username or email: [Sherlock](https://github.com/sherlock-project/sherlock), [Epieos](https://epieos.com/), ...
* Reverse image search: Yandex Images, Google Lens, TinEye
* Image metadata (EXIF): camera model, time, date, GPS coordinates.
* Whois: domain registration (owner, registration date)
* DNSDumpster: finds (hidden) subdomains
* [The Wayback Machine](https://archive.org/): deleted or older versions of pages
* Google Earth: timeline slider over the years; SunCalc: does the shadow match time and place?

To pick from many more: [OSINT Framework](https://osintframework.com/)

* **Epieos**: Can search for account names, usernames, can find common accounts like on Reddit or other websites, can find account names based on email addresses
* * You can look up which accounts are linked to an email address

* **Reverse Image search**: you search up an image and find the source of where the image came from, can get detailed information about an image
* * can tell you information like: who is the photographer? Does he/she know more about the company, can that be used?

**Whois**: the domain registration, who is the owner and WHO registered the domain, this typically gives you a user or personal that registered the domain, or the company they hired to do this for them

**Wayback Machine**:
* Tool that keeps copies of older version of webpages
* For example an employee that was fired, what has changed, can you use that information against this company

**Google Earch**:
* Has a timeline slider over the years, how the satellite changed over the years

**SunCalc**:
* Shows you the shadows time and place
* can help you figure out if shadows of images / places match time and date of when an image was taken, helps verify

## DNS Records as Intelligence
Published DNS records describe a company’s suppliers, not only its addresses.
* **MX** — who handles the mail: Google, Microsoft, or a host of their own.
* **TXT** / SPF — which senders may use the domain; each include: is one more service it sends through.
* **TXT** / DMARC — the policy for mail that fails (none, quarantine, reject) and where reports go.
* **NS** — who runs DNS; A / AAAA / CNAME — hosting and SaaS endpoints.

** Can use on the CLI**:
_dig target.is MX, dig target.is TXT, dig +short_
_target.is NS_

* DNS record is more than just mapping to a name and a DNS address

## Certificate Transparency
A publicly-trusted CA must publish every certificate it issues to public logs — so the logs can be searched without sending the target a single packet.

* [crt.sh](https://crt.sh/): search %.target.is for every name a certificate was issued to.
* Finds subdomains, internal and staging hostnames, and when each one first appeared.
* No wordlist and nothing that reaches the target — unlike DNS brute force, which is active and shows in their logs

* Tells you a lot about a company:
* * tells you when Certificates need to be renewed
* * certificates are sent to a log that actually anyone can view (check crt.sh)

* what can you do with this information?
* * can find sub-domains, a new web-page and they need somewhere to test it, so they are hosting on a new domain
* * this could potentially have weaknesses or have development servers that could potentially be publicly be accessible


## Documents Carry Metadata
A published file describes how it was made, in fields the author rarely sanitises.
* **PDF**: author, producing software and version, creation and modification dates — pdfinfo, exiftool.
* **Office**: docProps/core.xml and app.xml — last modified by, company name.
* **Repositories**: git author and commit dates (the Grey Literature slide’s “metadata in PDFs”).
* **Worth in a report**: who wrote it, with what, when — and whether it was sanitised before publication.

* **Word or converted PDFs** carrys meta-data: this actually tells you _who_ wrote the document
* * the whole edit history, who, what, when
* * by default the _whole_ history is in the document

* Repositories (e.g. Git)
* * authors, and people that did commits

## Technology Stack Fingerprinting
What a site already serves tells you what it runs — before anything is tested.

* **Response headers**: Server, X-Powered-By, cookie names.
* **HTML**: the generator meta tag, script and asset paths (/wp-content/, /static/js/).
* [Wappalyzer](https://www.wappalyzer.com/) names the stack and the versions it can see; an outdated version is the finding.
* **Job ads**: an “expert in AWS” posting is the company
stating its own stack

* **Webservers** carry frameworks, if there's any kind of webshop that contains payment providers
* * can view ads and find information about those

* **Response headers**: can find in development tools on the browsers, can find cookie names which can give you more information

* **Wappalyzer**: can show you framework versions, can then use that to find vulnerabilities like CVEs

---

# OPSEC

## What is OPSEC
### Definition:
**OPSEC (Operational Security)** is the process of
protecting individual pieces of data that could be
grouped together to give away critical information
(like your identity or location).

**The Risk**
* Every website logs your IP address, device type and "referrer"
* * gives a clear picture of who you are
* How do you protect against this?
* * VPNs could be useful
* * those that run the VPN servers however know who you are, so you need to trust them
* Look at what your browser sends to webservers
* * like screen size
* * plugins you have installed
* * sends a whole bunch of information about you to webservers
* * things that can easily identify you
* * this is how you can be tracked even without cookies
* * **How do you avoid this?**
* * * Use browsers that send fake information
* * * Don't be logged in on your personal account
* * * Don't run it at full screen (reveals screen resolution), configure it to send a specific browser code instead of a real one

## Protecting Hardware & Software
Isolating the research environment to protect the host
machine from malware and trackers.

* Use VMs, Isolate this away from your host machine
* never log into anything personal in your VM
* There are specific OS that can help with this

## Hiding Location and Identity
* **Location**: a VPN, Tor, or a network that is not yours (library, cafe). Each keeps your address from the target; none keeps it from the provider.
* **Fingerprinting**: screen size, fonts and user agent identify a device even without cookies. Use a script blocker, and a browser that has never logged into your own accounts.
* **Identity**: a **sock puppet** — a fake persona (AI photo), so that LinkedIn does not tell the target “John Smith viewed your profile”. 

**Not for this lab**: Lab 6 is passive-only and forbids
contact with staff — no fake account, no burner
SIM. Sock puppets are professional practice and a
terms-of-service violation everywhere

* **TOR**: Uses onion routing, does not know _you_ as the user, which is encrypted
* * none of the nodes or the relays know who you are, only where the packet is supposed to go

* Can use a public Wi-Fi, like a cafe: this masks you among other users of the cafe for example.

* Even without cookies, screen size, fonts and user agent can personally identify you
* use a script blocker and a browser that has never logged into your own accounts

* Use fake-profiles for LinkedIn, a new user with no information won't get very far, the profile needs to be believable, use for example AI generated pictures, stock photos can easily be reverse image searched

## Behavioral OPSEC (Human Factors)
Technology does not matter if human error occurs.

* **Avoid Cross-Contamination**: NEVER log into a personal account (Gmail, Facebook) inside your investigation VM. One cookie can link your real identity to your sock puppet.
* **Physical Separation**: Do not conduct investigations on your personal devices. 
* **Copy/Paste Discipline**: Ensure you do not accidentally paste a personal URL or password into a research window.

## Summary

### OSINT
```
The internet creates a massive amount of ”noise.”
OSINT is the process of filtering that noise to find the
”signal.”
Done by both defenders to see vulnerabilities and also attackers.
```

### OPSEC in OSINT
```
Preemptively mask your trail to evade identification
```

## Takeaway
* Be mindful of your digital footprint.
* Information you publish can be aggregated to attack you (spear phishing, identity theft, etc).
* Information employees publish can be aggregated to form a picture of an organization’s security posture.

* **Be mindful** of your own digital footprint, any personal information that could be used to identify you could easily be used against you.


## Lab 6: Open-Source Intelligence
* Select a target (company, organization) in Iceland
* Find everything you can about them using legal means
* Plan an attack (but don’t do it!)
* Nothing in the plan may be a crime: a legal gray zone is the most it may touch — no breaking and entering, no hacking, no bribery
* Name the method behind each finding (Whois, MX, CT log, metadata) — a finding with no method is not graded
* Use at least three different methods
* Cite every source properly — one citation manager (e.g., Zotero), exported as BibTeX

## Week6 Quiz
1. An analyst purchases a subscription to a commercial maritime database to track the movement of a cargo ship. Is this considered OSINT?
```Yes, because the information is available to anyone willing to pay the fee.```

2. A company's MX record points at a Google mail host. What does that tell an investigator?
```That the company's mail is handled by Google Workspace.```

3. In a "Red Team" (offensive) scenario, how might an ethical hacker use OSINT before launching a simulated attack?
```By reading job postings and LinkedIn profiles to see which cloud they use.``

4. Which factor creates the primary ethical and functional difference between a legitimate background check and "Doxing"?
```By reading job postings and LinkedIn profiles to see which cloud they use.```

5. You are trying to locate a specific Excel spreadsheet containing budget data hosted on a US university's website. Which search string would yield the best results?
```filetype:xls budget site:.edu```

6. A startup company quietly updates their "Our Team" page to remove the biography of a co-founder who was recently involved in a financial scandal. You need to retrieve the text of that biography as it appeared two weeks ago. Which tool is best suited for this task?
```The Wayback Machine (Archive.org)```

7. You query crt.sh for %.company.is. What do the results hold?
```Every name a publicly-trusted CA has issued a certificate for, with dates.```

8. An investigator creates a fake persona to join a private Facebook group. To make the account look authentic, they use a photo generated by AI (Artificial Intelligence). Why is this safer than using a photo found on Google Images?
```A stock photo can be traced back to its source by reverse image search, which exposes the persona.```

9. Lab 6 allows passive methods only. Which of these actions crosses the line into an active method?
```Running a port scan against the company's public address range.```

10. You are conducting an investigation inside a secure Virtual Machine (VM), and you open your personal webmail in a second tab of the same browser to check a message. Why is this a critical error?
```Your personal session cookies now sit in the browser that carries the investigation, so the two identities can be linked.```

---

# Computer Networks (Part 1)

## Structure and components
* What is a computer networks?
* * TV, console, laptop, desktop, switch, home router
* * lots of things connected with cables connected to other cables which eventually connect to some network
* running a cable isn't enough, you need to know which bits to send
* networks need to know how to communicate

### Network equipment
* **LAN switch**: forwards packets from one device to another device on the Local Area Network (LAN)
* **Router**: needs to take actual advanced decisions, not just what is on the other end
* * What path can a packet take to get to the other side of globe
* * whatever data packets come to the router and it needs to decide where do I need to send it so it gets to its final destination
* **Home route**: weird device that connect to a bunch of things, it's essentially a switch and a router, it connects your local area network to the internet, it contains a WAP (Wireless access point), does NAT (network address translation), your network shares a single IP address that needs to be translated to connect to devices on your local network to the internet.
* * Typically has a firewall built in to filter traffic
* * typically all of this in the home router is separate devices, but normally for your personal network it's all-in-one.

### Structure of the internet
What is the internet: The internet is multiple small networks connected together.
* Phone provider
* cellular network
* ISPs (internet service providers)
* * All networks

* AS: Autonomous system
* * controlled by one entity
* * Inbetween networks
* * controls which the routing policy, which packets are allowed to go through

* The network is decentralised: meaning that someone plugging in on one side doesn't need to know who's plugging in on the other side

* Networks are typically connected with autonomous systems
<img width="538" height="351" alt="image" src="https://github.com/user-attachments/assets/ac233469-2fc1-4d8f-a96c-9bb3271516c9" />

## Layered Architecture
**OSI**:
* Lower means smaller in scale
* * think about individual bits on the wire
* * more thinking about the details
* * how is a signal sent on the physical wire
* Layers are typically numbered
* OSI has more layers than TCP/IP

**TCP/IP**: (read bottom up)
These are just models, this shows the idea of the protocols.
Lower layers send data to the higher layers (like through APIs)

* **Link Layer**:
* * Link layer is tied to the physical layer, whether you use a physical cable, wried link etc
* * deals with connecting devices to one another
* * e.g. your laptop to a switch through a copper wire (ethernet direct connection)
* * one device to the next with a direct connection
* **Internet layer**:
* * Connecting devices through the network through multiple hops
* * requires several links typically and which path to take through the network
* * this takes me from one device to another device
* **Transport Layer**:
* * Connects, **not** devices, but programs and processes through the network
* * this is how your OS decides: there is a packet coming, do I send it to a webserver and emails and so on
* * typically these layers requires asking lower layers 
<img width="496" height="323" alt="image" src="https://github.com/user-attachments/assets/4cfefa97-9368-408f-bd96-86e75a2c5e72" />


### How is Data Delivered? - Packet Switching
* Data is broken into smaller packets
* each packet has a header
* * who sent it and where it needs to go
* receiver then assembles the packets
* packets can take different paths
* This is more resilient

---

## Problems and their solutions

### Identifying & Addressing
Problem: How do we identify a device among billions?

* **LAN: MAC address** (physical, e.g.
00:1A:2B:3C:4D:5E) — _hardcoded_ on the NIC
* * Used on the link layer to specify where packets need to go and to whom
* * useless on the internet, doesn't tell you actually which direction you need to go, only an address no information besides that.

* **Internet: IP address** (logical, e.g. 192.168.1.15) —
routable across the Internet
* * IP address however tells the packets where to go
* * they are routable across the internet, but gives you an actual idea of the location of where the packet needs to go (routers know where to send them).


* **Application: domain names** (e.g. canvas.ru.is) —
readable, and mapped to IP addresses by DNS
* * You type in a URL and the network layer protocol uses the IP address and you need to map between these, which is where the domain name comes in
* * there needs to be a mapping between IP addresses and domain name search

**This is the potential attacks**
* **Spoofing**: Faking the source address in a packet
* attacks on the mappings between addresses: ARP poisoning, DNS cache poisoning
* Certificates protects you against domains that are sending the IP address to a malicious destination by ensuring that the domain is challenged

### Finding the Path
Problem: How does a packet know which wire leads to the
destination?

* **Layer 2 (LAN)**: the switch’s **MAC table, broadcast, default gateway**
* **Layer 3 (Internet)**: routers keep **routing tables**: next hop per destination, built by protocols such as BGP
* * Keep routing/forwarding tables, thousands of entries, list a pattern for IP addresses (pre-fix of IP addresses) says packets with a range of these destinations IP addresses need to be forwarded to the next hop router
* * Routers speak to each other to exchange information about what is reachable and where

**Potential Attacks**:
* Routing tables can be attacked, which means that an attacker could essentially become a man-in-the-middle by intercepting traffic **BGP hijacking**
* Overloading the switch, until it falls back to broadcast
* * by filling the table, you get the switch to broadcast the traffic, so an attacker could read the traffic

### Application multiplexing
Problem: Which application gets the data once it arrives?

* **Ports**: 0–1023 well-known (HTTP 80, SSH 22); higher numbers ephemeral, one per client connection
* **Socket**: IP address + port = one connection
* * an application decides which socket gets the data and not the IP address

**Security Context: Attack Surface**:
Every **open port** is a potential entry port, there is an application like Every and port scanning (e.g. Nmap) is the reconnaissance step the labs start with

### Communication Language: What is a Protocol?
* **Definition**: the rules for the format, order and timing of the messages two entities exchange, and the behaviour expected of each.
* **Components**: syntax (format), semantics (meaning), timing (speed, timeouts), expected behaviour (what comes next).

**Security Context: Protocol vs. Reality**
Vulnerabilities arise when the implementation assumes that the other side follows the protocol.
* Assuming that the other side follows the protocol: BAD
* * Attackers aren't bound to protocols, so when you are implementing one side of the protocol, you need to assume that the other end is malicious and might send some random crap

## Physical + (Data) Link layer
### Physical Layer Functions
* Deals with transmitting and receiving bits over a physical medium
* Synchronization between sender and receiver, needs to know when a bit arrives
* Encoding, how a bit is represented, radio waves, signals

### Physical Layer; Security Context
* Wiretapping: copper radiates, so it can be tapped without cutting the wire.
* Jamming: denial of service against the medium (common on wireless).
* * Need to send loud enough noise at the right frequencies and the right signal can't get through
* Rogue devices: anything plugged into a wall port is inside the firewall.
* * If the attacker has access to the physical port at the LAN, they can plug their computer directly in, they are already behind the firewall!
* Rule #1: physical access beats every software control.

### Link Layer Functions
**Node-to-Node delivery on the same network**
Needs to deal with how to send from one device to the next
Needs to think about:
* **Framing**: determing the start and end of packets (framing) in the bit stream
* **Error detection and correction**: Deal with transmission errors
* **Medium access control**: Who gets to transmit when? Requires multiplexing on shared media (Wifi, Bus systems, etc.)
* **Flow control**: Don’t send faster than the receiver can handle 
* Provide an interface to the Network Layer that is  (somewhat) independent of type of physical lin

### Link Layer Protocols
* **Ethernet (802.3)**: wired LANs. Shared medium with collision detection (CSMA/CD); in practice point-to-point through switches.
* **Wi-Fi (802.11)**: _always_ a shared medium, every packet broadcast to everyone in range; collision avoidance (CSMA/CA).
* * has lots of collisions
* **Bluetooth (802.15.1)+*: personal area network; master/slave with frequency hopping (FHSS) against interference.
* * One device is the master and the slaves can only speak by asking nicely.
* **USB**: host-controlled polling — a device speaks only when the host asks.
* * Uses a bus, polling based, if all devices on the bus are connected on the same physical wire, means only one can transmit at a time, this uses polling and uses round robin to decide who speaks
* **ARP**: maps an IP address to a MAC address on the local link — by asking everyone.
* * uses broadcasting by asking everyone on the LAN who has which MAC address
* * This can cause ARP poisoning


### Layer 2 Vulnerabilities: Wired Networks
```
ARP Poisoning -> Man-in-the-middle
* Machanism: unsolicited ARP replied - "I am the router", "I am the victim"
* Result: traffic now flows through the attacker who can read and modify it
```

```
MAC Flooding
* Mechanism: thousands of random fake MAC addresses per second.
* Result: the table fills, the switch fails open and
broadcasts everything to every port.
```

### Layer 2 Vulnerabilities: Bluetooth
Each of these is an implementation bug. The design is why
they keep happening — and why they hurt.

* **Economy of Mechanism**: two stacks (Classic, LE) and dozens of profiles, so the attack surface is a product of optional features
* **Complete Mediation**: a pairing outlives the session, so one trust decision is permanent
* **Fail-Safe Defaults**: security is negotiated, not required — “Just Works” is a mode, not a bug
* * This is bad, if you are not sure if something is secure, deny it
* **Least Privilege**: trust is per device, not per capability — a paired speaker can claim to be a keyboard
* * Something can claim to be a keyboard, but can be something else entirely

* Bluetooth has TWO protocol stacks
* * Doubles the attack surface

* Anything you can do against bluetooth issues: always update the software, many of the known issues have been patched, but the problem is the design of the protocol, so it's easy for new vulnerabilities to be found in the future.

To look up: [BlueBorne](https://nvd.nist.gov/vuln/detail/CVE-2017-1000251) , [BleedingTooth](https://nvd.nist.gov/vuln/detail/CVE-2020-12351), [BIAS](https://nvd.nist.gov/vuln/detail/CVE-2020-10135), [KNOB](https://nvd.nist.gov/vuln/detail/CVE-2019-9506).


### Layer 2 Vulnerabilities: Rouge Access Points
A rogue access point listens for client probe requests (“Are you Starbucks-Guest?”) and answers them. Clients join it, and the attacker can then:

* **Capture packets**: all unencrypted traffic.
* **Spoof DNS**: google.com resolves to a fake login page.
* **Show a captive portal**: “Login to Free Wi-Fi” to collect credentials.

* Do not connect to random Wi-Fis, can easily be set-up rouge access points

### Layer 2 Vulnerabilities: Deauthentication
**Deauthentication / Jamming (DoS)**
```
* Mechanism: spoofed “deauth” management frames disconnect clients from the real access point.
* Goal: disruption, or forcing a reconnect to
capture the handshake for offline cracking.
```

### Layer 2 Vulnerabilities: Physical
**Physical Interface Trust (e.g., BadUSB)**
```
* Mechanism: A USB flash drive masquerading as a Human Interface Device (Keyboard).
* * Anything you plug in as USB is automatically trusted
* * A USB pendrive you expect to be a driver to read and write from, but it could actually be a keyboard and do malicious things to your computer
* Result: OS trusts keystrokes implicitly; allows instant script execution.
```

### Defending Layer 2
* **MAC flooding**: port security — cap the MAC addresses a port may learn, so the table cannot be flushed.
* * You should not be able to pick up a cable and connect to your computer and have access to the network.
* **ARP poisoning**: dynamic ARP inspection, or static ARP entries on the hosts that matter.
* **A rogue device on a wall port**: 802.1X — the port authenticates the device before it gets a network.
* **BadUSB**: no software control exists; the port is the control — disable it, or trust only your own cables.

The controls that matter sit in the switch, not in the
endpoint

## Further studies
* Look at the bluetooth attacks, what weakness was used and what made them possible?
* What is the best protection against bluetooth attacks
* How to defend/protect against rogue access points? Distinguish between what individuals and what organizations can do
