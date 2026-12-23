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

### Network Details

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


## Task 4. Academic Integrity Outcomes

## Task 5. IP Address Lookup
