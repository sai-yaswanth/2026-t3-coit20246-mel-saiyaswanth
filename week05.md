# Week 05 Tutorial Activities

## Task 1. Complete the Knowledge Test
- I have taken the Knowledge Test


## Task 2. View Routing Table

- ROUTING TABLE
 
![Routing Table](./images/week05-task02-routingtable.png)
        fig (2a)

## Description of Each Row in the Routing Table

### IPv4 Routing Table

| Destination Prefix | Next Hop | Description |
|---|---|---|
| 255.255.255.255/32 | 0.0.0.0 | Used to broadcast packets to all devices on the local network. |
| 224.0.0.0/4 | 0.0.0.0 | Used to send multicast packets to a group of devices. |
| 192.168.1.255/32 | 0.0.0.0 | Represents the broadcast address of my local subnet. |
| 192.168.1.106/32 | 0.0.0.0 | Represents the IPv4 address assigned to my computer. |
| 192.168.1.0/24 | 0.0.0.0 | Represents my local network, where devices can communicate directly. |
| 0.0.0.0/0 | 192.168.1.1 | Represents the default route that forwards packets through my router when no more specific route matches. |

### IPv6 Routing Table

| Destination Prefix | Next Hop | Description |
|---|---|---|
| ff00::/8 | :: | Used for IPv6 multicast communication. |
| fe80::fc6e:3834:5e23:b962/128 | :: | Represents my computer's IPv6 link-local address. |
| fe80::/64 | :: | Used for communication within the local network link. |
| fd00::a9d9:250:a213:6a98/128 | :: | Represents the unique local IPv6 address assigned to my computer. |
| fd00::/64 | :: | Represents the directly connected unique local IPv6 network. |

### Observation

From this task, I understood how my computer uses the routing
table to decide where network packets should be sent. All the
routes shown above use interface index 3, which represents my
Wi-Fi adapter. My computer communicates directly with devices
on the local network and uses the default gateway, 192.168.1.1,
to reach external networks when no more specific route exists.



 
## Task 3. IP Network Design

## Team Members
| Name | Student ID |
|---|---|
| Mallam Sai Yaswanth | 12348641 |
| Sandeep Linga | 12346695 |
## a) IPv4 Address Allocation

The last four digits of my student ID are 8641, so I selected 86.41 as the first two octets for LAN A. My teammate Sandeep's student ID ends with 6695, so LAN B starts with 66.95. For the WAN connection, we selected 10.0.0.0/24. All three networks use a /24 subnet mask.

## b) Network Details

| Network | Network Address | Subnet Mask |
|---|---|---|
| LAN A | 86.41.1.0/24 | 255.255.255.0 |
| LAN B | 66.95.1.0/24 | 255.255.255.0 |
| WAN | 10.0.0.0/24 | 255.255.255.0 |

### Table of Devices and Addresses

| Device | Interface | Assigned IP Address | Default Gateway |
|---|---|---|---|
| PC1 | Ethernet | 86.41.1.10/24 | 86.41.1.1 |
| PC2 | Ethernet | 86.41.1.11/24 | 86.41.1.1 |
| PC3 | Ethernet | 86.41.1.12/24 | 86.41.1.1 |
| PC4 | Ethernet | 66.95.1.10/24 | 66.95.1.1 |
| PC5 | Ethernet | 66.95.1.11/24 | 66.95.1.1 |
| Router R1 | LAN | 86.41.1.1/24 | N/A |
| Router R1 | WAN | 10.0.0.1/24 | N/A |
| Router R2 | WAN | 10.0.0.2/24 | N/A |
| Router R2 | LAN | 66.95.1.1/24 | N/A |
| Switch S1 | Ethernet Ports | Not Required | N/A |
| Switch S2 | Ethernet Ports | Not Required | N/A |

The switches operate at Layer 2 and do not require IP addresses for basic Ethernet frame forwarding.
 ### Network Diagram
 ![Network Diagram](./images/week05-task03-network-final.png)
   fig(3a)

 - Draw.io File
 - [Original Draw.io File](./Images/week05-task03-network-final.drawio)

LAN A consists of three computers connected to Switch S1, while LAN B consists of two computers connected to Switch S2. Each switch is connected to a router. Both routers are connected through a 1 Gb/s point-to-point Ethernet WAN link, allowing communication between the two LANs
## c) Routing Tables

### PC1, PC2 and PC3

| Destination Network | Next Hop | Interface |
|---|---|---|
| 86.41.1.0/24 | Directly Connected | Ethernet |
| 0.0.0.0/0 | 86.41.1.1 | Ethernet |

### PC4 and PC5

| Destination Network | Next Hop | Interface |
|---|---|---|
| 66.95.1.0/24 | Directly Connected | Ethernet |
| 0.0.0.0/0 | 66.95.1.1 | Ethernet |

### Router R1

| Destination Network | Next Hop | Interface |
|---|---|---|
| 86.41.1.0/24 | Directly Connected | LAN |
| 10.0.0.0/24 | Directly Connected | WAN |
| 66.95.1.0/24 | 10.0.0.2 | WAN |

### Router R2

| Destination Network | Next Hop | Interface |
|---|---|---|
| 66.95.1.0/24 | Directly Connected | LAN |
| 10.0.0.0/24 | Directly Connected | WAN |
| 86.41.1.0/24 | 10.0.0.1 | WAN |

### Switch S1 and Switch S2

Both switches maintain MAC address tables instead of IP routing tables because they operate at the Data Link Layer.

## d) ICMP/IP Packet Diagram

Consider PC1 sending an ICMP Echo Request to PC4. The packet is captured at the outgoing WAN interface of Router R1.

![ICMP Packet Diagram](./images/week05-task03-icmp-final.png)
fig(3b)
 - Draw.io File

- [Original Draw.io File](./images/week05-task03-icmp-final.drawio)

### Packet Details

| Packet Field | Value |
|---|---|
| Source IP Address | 86.41.1.10 |
| Destination IP Address | 66.95.1.10 |
| Source MAC Address | Router R1 WAN Interface |
| Destination MAC Address | Router R2 WAN Interface |
| IPv4 Protocol Number | 1 (ICMP) |
| ICMP Type | 8 (Echo Request) |
| ICMP Code | 0 |

### Packet Components

| Packet Component | Size |
|---|---|
| Ethernet II Header | 14 Bytes |
| IPv4 Header | 20 Bytes (without options) |
| ICMP Header | 8 Bytes |
| ICMP Data | Variable Size |
| Ethernet FCS | 4 Bytes (often not captured) |

### MAC Addresses at Each Stage

| Transmission | Source MAC Address | Destination MAC Address |
|---|---|---|
| PC1 to Router R1 | PC1 Ethernet Interface | R1 LAN Interface |
| Router R1 to Router R2 | R1 WAN Interface | R2 WAN Interface |
| Router R2 to PC4 | R2 LAN Interface | PC4 Ethernet Interface |

### Explanation

When PC1 sends a ping request to PC4, the packet first reaches Router R1 through Switch S1. Router R1 checks its routing table and forwards the packet to Router R2 through the WAN link. Router R2 then forwards the packet to PC4 through Switch S2. The source and destination IP addresses remain the same throughout the communication, but the MAC addresses change at each routed hop.



## Task 4. Academic Integrity Outcomes


## Selected Scenario

A student was struggling to complete an individual assignment before the deadline. The student asked a friend for their completed assignment, copied several sections and submitted them as their own work.

## Academic Integrity Breach

This situation involves plagiarism and unauthorised collaboration (collusion) if the friend knowingly shared their assignment for copying. The student should have started the assignment earlier, completed their own work and approached the lecturer for assistance when facing difficulties.

## Outcomes According to CQU Policy

According to CQUniversity's Student Academic Integrity Policy and Procedure, possible outcomes include academic integrity training, deduction of marks, failure of the assessment or more serious penalties. The severity of the breach and the final outcome depend on the circumstances, evidence and previous misconduct history.

## Fairness of the Outcome

In my opinion, an appropriate penalty is fair because every student is expected to complete their own work. Students who spend their time studying and completing assignments honestly should not be placed at a disadvantage compared to students who copy others' work.

## Future Consequences

Even if academic misconduct is not identified immediately, it can create problems in the future. The student may lack the knowledge and practical skills needed for their career. If the misconduct is discovered later, it may also affect their academic record, qualification and professional reputation.

## Recommendations

1. Students should complete their assignments independently, manage their time properly and acknowledge all sources used in their work.

2. Students should seek guidance from their lecturers or the Academic Learning Centre when they face difficulties instead of copying or sharing individual assignments.

## Reference

CQUniversity Australia. Academic Misconduct – Understanding the Process.

https://www.cqu.edu.au/study/experience/support/academic-integrity/academic-misconduct-understanding-the-process

## Task 5. IP Address Lookup
# Task 5 – IP Address Lookup

## Objective

The purpose of this task is to understand how accurately an online IP address lookup website identifies my network and geographical location using two different Internet connections.

Website used: https://whatismyipaddress.com/

## Network 1 – Home Wi-Fi

![Home Wi-Fi IP Lookup](./images/week05-task05-homewifi.png)
     fig (5a)

## Network 2 – Mobile Hotspot

![Mobile Hotspot IP Lookup](./images/week05-task05-hotspot.png)
      fig (5b)

## Comparison of IP Address Lookup Results

| Detail | Home Wi-Fi | Mobile Hotspot |
|---|---|---|
| Public IPv4 Address | 124.170.32.3 | 101.117.127.218 |
| Public IPv6 Address | Not Detected | 2405:6e00:282c:6eca:1994:feb:2f82:9850 |
| Internet Service Provider | iiNET Limited | Vodafone Australia Pty Limited |
| City | Melbourne | Melbourne |
| State | Victoria | Victoria |
| Country | Australia | Australia |
| Exact Residential Address | Not Identified | Not Identified |

## How Accurately Does It Identify My Location?

In both tests, the website correctly identified my city as Melbourne, state as Victoria and country as Australia. However, it did not identify my exact residential address. This shows that IP address lookup websites can provide an approximate geographical location rather than an exact physical location.

## What IP Address Is Identified?

The website displayed the public IP addresses used by my Internet connections rather than my computer's private IPv4 address, which was 192.168.1.106 when connected to my home Wi-Fi. The public IPv4 address may be shared by multiple devices through Network Address Translation (NAT).

## Why Are the IP Addresses Different?

When I switched from home Wi-Fi to my mobile hotspot, both the public IPv4 address and Internet service provider changed. My home Wi-Fi was identified as iiNET, while my mobile hotspot was identified as Vodafone Australia. The mobile network also showed a public IPv6 address, whereas no public IPv6 address was detected on my home Wi-Fi.

