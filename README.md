# Computer Networks (Complete Course Notes) 🌐

Welcome to the comprehensive guide on **Computer Networks**. This documentation covers fundamental networking concepts, architectures, transmission media, protocols, and wireless communication systems, structured across 5 core units.

---

## 📚 Table of Contents
1. [Unit I: Introduction & Core Elements](#unit-i-introduction--core-elements)
2. [Unit II: Multiplexing, Modulation & Standards](#unit-ii-multiplexing-modulation--standards)
3. [Unit III: Routing, Congestion Control & TCP/IP](#unit-iii-routing-congestion-control--tcpip)
4. [Unit IV: Application Layer Protocols & Network Security](#unit-iv-application-layer-protocols--network-security)
5. [Unit V: Wireless & Advanced Networks](#unit-v-wireless--advanced-networks)

---

## Unit I: Introduction & Core Elements

### What is a Computer Network?
A computer network is an interconnected collection of computers, servers, mobile devices, or other digital peripherals that communicate and share resources, data, and information efficiently.

### Core Network Components
* **Nodes:** Devices connected within the network (e.g., Computers, Printers, Servers).
* **Transmission Media:** Physical or wireless pathways for data (e.g., Optical Fiber, Coaxial Cables, Wi-Fi).
* **NIC (Network Interface Card):** Hardware built into devices to facilitate network connection.
* **Networking Devices:** Hardware used to route/manage traffic (e.g., Routers, Switches, Hubs, Modems).
* **Protocols:** Standardized sets of rules governing data transmission (e.g., TCP/IP, HTTP, FTP).

### Network Classifications (LAN vs MAN vs WAN)
| Network Type | Area Covered | Speed | Cost | Example |
| :--- | :--- | :--- | :--- | :--- |
| **LAN** (Local Area Network) | Short (Home/Office) | High (100 Mbps - 10 Gbps) | Low | Office internal network |
| **MAN** (Metropolitan Area Network) | City-wide / Metropolitan | Medium-High | Medium-High | Metropolitan campus network |
| **WAN** (Wide Area Network) | Large Area / Countries / Global | Low-Medium | High | The Internet |

### Network Topologies
* **Bus Topology:** Devices connect to a single central cable. Simple and cheap, but vulnerable to central cable failure.
* **Star Topology:** All devices connect to a central hub/switch. Easy to troubleshoot; if the central device fails, the whole network goes down.
* **Ring Topology:** Circular device arrangement. Predictable orderly data flow with fewer collisions.
* **Mesh Topology:** High redundancy where every node connects directly to every other node. Highly reliable but expensive.
* **Tree Topology:** Hierarchical structure combining multiple star topologies onto a central bus.
* **Hybrid Topology:** Combination of two or more different topologies (e.g., Star-Bus).

### Data Flow & Signals
* **Transmission Modes:**
    * *Simplex:* One-way communication only (e.g., TV Broadcast).
    * *Half Duplex:* Both directions, but only one at a time (e.g., Walkie-Talkie).
    * *Full Duplex:* Both directions simultaneously (e.g., Telephone calls).
* **Analog vs Digital Signals:**
    * *Analog Signals:* Continuous waves, variations smoothly change over time, highly sensitive to noise (e.g., Human Voice).
    * *Digital Signals:* Discrete binary values (0s and 1s), less affected by noise, easily compressed/encrypted (e.g., Computer Data).

---

## Unit II: Multiplexing, Modulation & Standards

### Transmission Systems
* **Baseband Transmission:** Transmits original digital signals directly without modulation. The entire bandwidth is allocated to a single signal (Common in LANs / Ethernet).
* **Broadband Transmission:** Modulates signals onto separate frequency bands to transmit multiple data streams simultaneously over a single medium using Frequency Division Multiplexing (FDM).

### Multiplexing Techniques
* **FDM (Frequency Division Multiplexing):** Divides total bandwidth into distinct frequency slots (e.g., Radio/TV Broadcasting).
* **TDM (Time Division Multiplexing):** Allocates discrete, fixed time slots to different users sequentially on a digital channel.
* **Statistical Multiplexing:** Dynamic time slot allocation that adjusts based on active demand, avoiding idle slot wastage.

### Modulation Types
* **Amplitude Modulation (AM):** Changes carrier signal amplitude based on the data; frequency/phase remain constant. Sensitive to noise.
* **Frequency Modulation (FM):** Modulates carrier frequency; amplitude remains constant. High noise resistance and better quality.
* **Phase Modulation (PM):** Modulates the phase of the carrier signal to convey information.

### Switching Techniques
* **Circuit Switching:** Establishes a dedicated physical path between sender and receiver for the duration of communication (e.g., Traditional Telephone networks).
* **Message Switching:** Uses a "store-and-forward" mechanism to pass the entire message down the line. Significant latency.
* **Packet Switching:** Breaks data into small independent packets containing headers with routing information (The operational basis of the Internet).
* **Virtual Circuit:** A logical pre-defined connection path within a packet-switching environment.

### IEEE LAN Standards & Technologies
* **IEEE 802.3 (Ethernet):** Wired LAN standard defining physical media, collision detection (CSMA/CD), and frame layouts.
* **Fast Ethernet:** An upgrade to the 802.3 standard boosting speeds up to 100 Mbps.
* **IEEE 802.4 (Token Bus):** Industrial bus topology using a logical token-passing scheme.
* **IEEE 802.5 (Token Ring):** Sequential ring topology where only the token holder transmits data, avoiding data collision.
* **FDDI (Fiber Distributed Data Interface):** Dual-ring token passing network built over fiber optics operating at 100 Mbps.

---

## Unit III: Routing, Congestion Control & TCP/IP

### Routing Algorithms
* **Shortest Path Routing:** Selects the path minimizing cost metrics (distance, delay, bandwidth) via algorithms like Dijkstra.
* **Distance Vector Routing:** Distributed protocol where neighbors periodically share routing table updates (e.g., RIP).
* **Link State Routing:** Routers flood Link State Advertisements (LSAs) so every node calculates a map of the full topology (e.g., OSPF).

### Transmission Variations
* **Unicast:** Point-to-point delivery from one specific sender to one specific receiver.
* **Multicast:** One-to-many delivery targeting a designated group of receivers simultaneously.
* **Broadcast:** One-to-all delivery sending data to every device on the network segment (e.g., ARP Request).

### Network Optimization
* **Congestion Control:** Techniques to regulate traffic preventing buffer overloads, delays, or packet drops.
* **Traffic Shaping:** Buffering data temporarily to regulate transmission rates and guarantee smooth data flow (e.g., Quality of Service management).

### Architectural Models: OSI vs TCP/IP
The communication process is broken down across distinct functional layers:

| Layer # | OSI Model Layer | TCP/IP Model Layer | Primary Function |
| :---: | :--- | :--- | :--- |
| 7 | Application Layer | Application Layer | User interface services (HTTP, FTP, SMTP, DNS) |
| 6 | Presentation Layer | Application Layer | Data formatting, encryption, and compression |
| 5 | Session Layer | Application Layer | Establishing, maintaining, and terminating sessions |
| 4 | Transport Layer | Transport Layer | End-to-end reliability and flow control (TCP, UDP) |
| 3 | Network Layer | Internet Layer | Logical addressing and path routing (IP, ICMP) |
| 2 | Data Link Layer | Network Access Layer | Framing, MAC addressing, and local link error control |
| 1 | Physical Layer | Network Access Layer | Bit stream transmission over physical mediums |

### Core Internet Protocols
* **TCP (Transmission Control Protocol):** Connection-oriented, reliable protocol using 3-way handshakes, sequence tracking, and error retransmissions.
* **UDP (User Datagram Protocol):** Connectionless, lightweight, and fast protocol without transmission confirmations; ideal for real-time video streaming or gaming.
* **IP (Internet Protocol):** Handles packet addressing and fragmentation using source/destination coordinates (IPv4 or IPv6).
* **ARP (Address Resolution Protocol):** Resolves a known IP address to a physical MAC address.
* **RARP (Reverse ARP):** Requests an IP address mapping for a known hardware MAC address (now superseded by DHCP).
* **ICMP (Internet Control Message Protocol):** Transmits diagnostic logs and transmission error reports (Used by `ping` and `traceroute`).

---

## Unit IV: Application Layer Protocols & Network Security

### Protocols & Web Standards
* **HTTP (HyperText Transfer Protocol):** A stateless client-server protocol used to deliver hypertext documents on the World Wide Web.
* **URL (Uniform Resource Locator):** A unique addressing system locating a specific network resource (Includes protocol, domain, and path elements).
* **Telnet:** A basic terminal emulation protocol providing remote access via plain-text command lines (Port 23).
* **FTP (File Transfer Protocol):** A dual-channel protocol used to upload or download files across a network client and server architecture (Port 21).
* **SMTP (Simple Mail Transfer Protocol):** Standard protocol engineered for routing outgoing emails between mail servers (Port 25).
* **MIME (Multipurpose Internet Mail Extensions):** Extends standard email text formats to support non-text attachments like audio, video, and images.
* **ISDN (Integrated Services Digital Network):** Telephony framework for digital voice and data integration over a single link. It utilizes **B Channels** (Bearer at 64 kbps for data) and **D Channels** (Delta at 16 kbps for signaling).

### Network Security & Firewalls
Network Security preserves data infrastructure across four tenets: **Confidentiality, Integrity, Availability, and Authentication**.

* **Firewall Technologies:**
    * *Packet Filtering (Network-Level):* Inspects packet header metadata (IPs, Ports, Protocols) rapidly against an entry rule list.
    * *Proxy Firewall (Application-Level):* Evaluates the data payload context directly; highly secure but resource-intensive.
    * *Screening Routers:* Basic edge infrastructure sorting entry/exit packet streams.
* **Firewall Challenges:** Complex rule configurations, potential latency impacts, inability to prevent internal threat leaks, and vulnerability to malicious payloads hidden inside encrypted traffic streams.

---

## Unit V: Wireless & Advanced Networks

### Fundamentals of Wireless Systems
Wireless architectures exchange data utilizing electro-magnetic frequencies (Radio waves, Satellites, or Infrared) instead of physical wire lines.

* **Cellular Infrastructure:** Divides regions into smaller sub-cells governed by local Base Stations. 
    * *Frequency Reuse:* Reassigns identical channel bands across distant cells to leverage restricted spectral bandwidths without cross-interference.
    * *Cell Splitting:* Subdivides over-congested cells into smaller units to double local network user capacities.
    * *Cell Sectoring:* Utilizes directional tracking antennas to isolate coverage channels and decrease signal distortion.

### Signal Transmission Anomalies
* **Multipath Propagation:** Signal scattering, reflection, and refraction creating multiple wave arrivals at the receiver end.
* **Path Loss:** Natural degradation of signal amplitude over a physical travel distance.
* **Slow Fading:** Long-term signal power fluctuations caused by major geographical obstructions like hills or buildings.
* **Fast Fading:** Rapid signal fluctuations occurring over brief millisecond windows due to multipath wave interference.

### Wireless Network Profiles Summary
| Network Type | Operational Range | Core Technology | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Wireless PAN** | ~10 Meters | Bluetooth, Infrared (IR) | Personal wearable and peripheral links |
| **Wireless LAN** | ~100 Meters | Wi-Fi (IEEE 802.11) | Local domestic and workplace internet access |
| **Wireless MAN** | 10 - 50 KM | WiMAX (IEEE 802.16), 4G/5G | Campus loops and city-wide internet distribution |
| **Wireless WAN** | Global Coverage | Cellular (4G/5G), Satellites | International cellular links and mobile roaming |
| **Wireless Sensor (WSN)** | Localized | Zigbee, WirelessHART | Automation tracking and agricultural monitoring |
| **Mobile Ad-Hoc (MANET)**| Dynamic | Wi-Fi Direct, Peer-to-Peer | Infrastructure-less configurations (Military/Disaster) |
| **Satellite Networks** | Global Coverage | GEO, MEO, LEO Satellites | Worldwide GPS links and remote broadband internet |

---
