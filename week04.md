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
- Draw.io file ([Network Diagram - Draw.io](./Images/week4-task4-ping.drawio)

| Device        | IP Address   | MAC Address       |
|---------------|--------------|-------------------|
| Windows Host  | 192.168.56.1 | 0a:00:27:00:00:0d |
| OpenWRT Guest | 192.168.56.2 | 08:00:27:cf:14:47 |


![ARP Packet Diagram](./images/week04-task04-arp.png)
- Draw.io file [ARP Diagram - Draw.io](./Images/week4-task4-arp.drawio)

| Packet Component        | Size         |
|-------------------------|--------------|
| Ethernet II header      | 14 bytes     |
| ARP message (data)      | 28 bytes     |
| Footer (not captured)   | 0 bytes      |
| **Total captured size** | **42 bytes** |


![ICMP Packet Diagram](./images/week04-task04-icmp.png)
- Draw.io file [ICMP Diagram - Draw.io](./Images/week4-task4-icmp.drawio)


 
