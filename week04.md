# Week 04 Tutorial Activities

## Task 1. Complete the Knowledge Test
- I have taken the Knowledge Test


## Task 2. Project Initiation
 I have joined into the projuct group MEL Group 8

 
## Task 3. Draw Network Diagrams
Part A: I created a switched LAN diagram using one network switch connected to four PCs. I labelled each device clearly.
![LAN A Diagram](./images/week04-task03-lana.png)
                  fig(3a)


   
Part B: I created another network diagram with three switches. Two access switches are connected to a central switch, and each access switch connects to four PCs. This creates a star topology with eight PCs in total.
![LAN B Diagram](./images/week04-task03-lanb.png)
                   fig(3b0)


 ## Task 4. Analyse Ping Packet Capture 
 I captured the ping packets between my Windows host and the OpenWRT Linux guest using Wireshark. I applied the display filter arp || icmp to view only the ARP and ICMP packets.
![Network Diagram](./images/week04-task04-ping.png)
                  fig(4a)
- Draw.io file ([Network Diagram - Draw.io](./Images/week4-task4-ping.drawio)

| Device        | IP Address   | MAC Address       |
|---------------|--------------|-------------------|
| Windows Host  | 192.168.56.1 | 0a:00:27:00:00:0d |
| OpenWRT Guest | 192.168.56.2 | 08:00:27:cf:14:47 |


![ARP Packet Diagram](./images/week04-task04-arp.png)
                fig(4b)
- Draw.io file [ARP Diagram - Draw.io](./Images/week4-task4-arp.drawio)

  

| Packet Component        | Size         |
|-------------------------|--------------|
| Ethernet II header      | 14 bytes     |
| ARP message (data)      | 28 bytes     |
| Footer (not captured)   | 0 bytes      |
| **Total captured size** | **42 bytes** |


![ICMP Packet Diagram](./images/week04-task04-icmp.png)
                     fig(4c)



| Packet Component        | Size         |
|-------------------------|--------------|
| Ethernet II header      | 14 bytes     |
| IPv4 header             | 20 bytes     |
| ICMP header             | 8 bytes      |
| ICMP data (payload)     | 32 bytes     |
| Footer (not captured)   | 0 bytes      |
| **Total captured size** | **74 bytes** |


- Draw.io file [ICMP Diagram - Draw.io](./Images/week4-task4-icmp.drawio)


### **Purpose of ARP Packets**

ARP (Address Resolution Protocol) is used to find the MAC address of a device using its IP address within a local network. In my packet capture, the Windows host (`192.168.56.1`) sent an ARP request to the broadcast address to find the MAC address of the OpenWRT guest (`192.168.56.2`). OpenWRT responded with its MAC address (`08:00:27:cf:14:47`). Later, OpenWRT also requested the MAC address of the Windows host. This process helped both devices identify each other and communicate successfully over the local network.

### **Explanation of the First Two ICMP Packets**

\- **Packet 5 – ICMP Echo Request:** The Windows host (`192.168.56.1`) sent an Echo Request to the OpenWRT guest (`192.168.56.2`) to check whether it was reachable. The packet size was 74 bytes, with ICMP Type 8 and Code 0.

\- **Packet 6 – ICMP Echo Reply:** The OpenWRT guest (`192.168.56.2`) responded by sending an Echo Reply back to the Windows host (`192.168.56.1`). The packet size was 74 bytes, with ICMP Type 0 and Code 0.

The successful Echo Reply confirmed that both devices were connected and able to communicate with each other over the network.


 
