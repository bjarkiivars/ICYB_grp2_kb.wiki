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
