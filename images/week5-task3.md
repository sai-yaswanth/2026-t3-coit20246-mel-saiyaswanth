# Task 3 – IP Network Design

## Team Members

| Name | Student ID |
|---|---|
| Mallam Sai Yaswanth | 12348641 |
| Sandeep Linga | 12346695 |

## a) IPv4 Address Allocation

The last four digits of my student ID are 8641, so LAN A uses 86.41 as its first two octets. Sandeep's last four digits are 6695, so LAN B uses 66.95. We selected 10.0.0.0/24 for the WAN. All three networks use the subnet mask 255.255.255.0.

| Network | Network address | Subnet mask |
|---|---|---|
| LAN A | 86.41.1.0/24 | 255.255.255.0 |
| LAN B | 66.95.1.0/24 | 255.255.255.0 |
| WAN | 10.0.0.0/24 | 255.255.255.0 |

| Device | Interface | Assigned IP address | Default gateway |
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
| Switch S1 | Ethernet ports | Not required | N/A |
| Switch S2 | Ethernet ports | Not required | N/A |

The switches are Layer 2 devices and do not need IP addresses to forward Ethernet frames. The two LAN address ranges are used only in this isolated test network as required by the task.

## b) Network Diagram

![Network Diagram](./Images/week5-task3-network-final.png)

[Original Draw.io file](./Images/week5-task3-network-final.drawio)

LAN A consists of three computers connected to Switch S1. LAN B has two computers connected to Switch S2. Each switch is connected to a router, and both routers are connected through a 1 Gb/s point-to-point Ethernet WAN link.

## c) Routing Tables

### PC1, PC2 and PC3 (each uses the following routing table)

| Destination network | Next hop | Interface |
|---|---|---|
| 86.41.1.0/24 | Directly connected | Ethernet |
| 0.0.0.0/0 | 86.41.1.1 | Ethernet |

### PC4 and PC5 (each uses the following routing table)

| Destination network | Next hop | Interface |
|---|---|---|
| 66.95.1.0/24 | Directly connected | Ethernet |
| 0.0.0.0/0 | 66.95.1.1 | Ethernet |

### Router R1

| Destination network | Next hop | Interface |
|---|---|---|
| 86.41.1.0/24 | Directly connected | LAN |
| 10.0.0.0/24 | Directly connected | WAN |
| 66.95.1.0/24 | 10.0.0.2 | WAN |

### Router R2

| Destination network | Next hop | Interface |
|---|---|---|
| 66.95.1.0/24 | Directly connected | LAN |
| 10.0.0.0/24 | Directly connected | WAN |
| 86.41.1.0/24 | 10.0.0.1 | WAN |

Switch S1 and S2 use MAC address tables rather than IP routing tables.

## d) ICMP/IP Packet Diagram

Consider PC1 sending an ICMP Echo Request to PC4. The packet is captured on the outgoing WAN interface of Router R1.

![ICMP Packet Diagram](./Images/week5-task3-icmp-final.png)

[Original Draw.io file](./Images/week5-task3-icmp-final.drawio)

| Packet field | Value |
|---|---|
| Source IP address | 86.41.1.10 |
| Destination IP address | 66.95.1.10 |
| Source MAC address | Router R1 WAN interface |
| Destination MAC address | Router R2 WAN interface |
| IPv4 protocol number | 1 (ICMP) |
| ICMP type | 8 (Echo Request) |
| ICMP code | 0 |

### MAC Addresses at Each Stage

| Transmission | Source MAC address | Destination MAC address |
|---|---|---|
| PC1 to Router R1 | PC1 Ethernet interface | R1 LAN interface |
| Router R1 to Router R2 | R1 WAN interface | R2 WAN interface |
| Router R2 to PC4 | R2 LAN interface | PC4 Ethernet interface |

When PC1 sends a ping request to PC4, the packet first reaches Router R1 through Switch S1. Router R1 checks its routing table and forwards the packet to Router R2 through the WAN link. Router R2 then forwards it to PC4 through Switch S2. The source and destination IP addresses remain unchanged, while the MAC addresses change at each routed hop.

## Observation

Through this task, I learned how two separate local networks can communicate through routers. I also understood how to assign IPv4 addresses, prepare routing tables and identify the IP and MAC addresses in an ICMP packet.
