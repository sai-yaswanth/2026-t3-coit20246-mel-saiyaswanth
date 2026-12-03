# Week 03 Tutorial Activities

## Task 1. Complete the Knowledge Test
I have done Knowledge Test
## Task 2. View Your Addresses

- **IPv4 Address**:	Identifies your computer on an IPv4 network
- **IPv6 Address**	Identifies your computer on an IPv6 network
- **Physical Address (MAC)**	Uniquely identifies your network adapter at the hardware level.
- **Subnet Mask**	Identifies which portion of the IPv4 address represents the network and which represents the host.
- **Default Gateway**	Identifies the router that forwards traffic from your local network to other networks or the internet.
- **DNS Server**	Identifies the server that translates domain names into IP addresses.
- **DHCP Server**	Identifies the server that automatically assigns IP configuration to your computer.

| Network Information | Computer's Details |
| --- | --- |
| Host Name | yashwanth |
| IPv4 Address | 192.168.56.1 (Preferred) |
| IPv6 Address | fd00::a9d9:250:a213:6a98 (Preferred) |
| MAC Address | 58-CE-2A-39-78-E4 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DNS Server | fe80::8e86:ddff:fe3b:dc61%3 |
| DHCP Server | 192.168.1.1 |

The below screenshot gives the details of my computers addressses

![The addresses of my own computer](./images/week03-task2-ipconfig.png)


                                       
## Task 3. Ping Your Local Router
### Values of Delays
- **Minimum delay:** 2ms
- **Maximum delay:** 26ms
- **Average delay:** 11ms
- **Packets received:** 4/4 (100%)
- **Packets Loss:** 0%
- I have found these values of delays by using ping command along with default gateway value of my own router
  ### Factors Affecting Network Delay

There are different reasons why network delay can change. If my computer is far away from the Wi-Fi router, the signal may become weak and take more time to respond. Also, when many devices are connected to the same Wi-Fi, the network may become busy and cause some delay. Other things like nearby Wi-Fi networks, Bluetooth devices and router performance can also affect the connection. Using a Wi-Fi connection may sometimes give different response times compared to using an Ethernet cable.



![Ping Local Router](./images/week03-task03-pingrouter.png)


## Task 4. Ping your OpenWRT Linux Server

1. Server Addresses
Commands used:

- ip link
- ip addr

OpenWRT server addresses:

| Interface | IP Address | MAC Address |
| --- | --- | --- |
| lo | 127.0.0.1/8 | 00:00:00:00:00:00 |
| eth1 | 10.0.3.15/24 | 00:00:27:8b:4d:a4 |
| br-mng | 192.168.56.2/24 | 00:00:27:cf:14:47 |

**2. Packet Capture Command**
- tcpdump -i any -nn -w /tmp/week3-task4-ping.pcap icmp

**3. Ping Command**
- ls -lh /tmp/week3-task4-ping.pcap
- The capture reported 40 packets received, and the PCAP file was approximately 62 KB. I transferred the file to my Windows Downloads folder using:

- scp root@192.168.56.2:/tmp/week3-task4-ping.pcap "$env:USERPROFILE\Downloads\"

## Task 5. Academic Integrity Policy

The five (5) levels of breach of academic integrity. 

- Inappropriate academic conduct - Level 1
 
- Minor academic misconduct - level 2
 
- Moderate academic misconduct - level 3
 
- Substantial academic misconduct - level 4
 
- Serious academic misconduct - level 5

[View My PDF](https://delivery-cqucontenthub.stylelabs.cloud/api/public/content/student-academic-integrity-policy-and-procedure-938665.pdf)
 
## Task 7. Find Addresses of a Website
### 1. Website Selected
I selected the Geoscience Australia website: https://www.ga.gov.au/. I chose this website because it is an Australian government website and is less commonly selected.

### 2. IPv4 Address (A Record)
- Command:
  nslookup -type=A www.ga.gov.au
  ### Addresses found:
  - 13.224.181.36
  - 13.224.181.18
  - 13.224.181.89
  - 13.224.181.96

### 3. IPv6 Address (AAAA Record)
- Command:
   nslookup -type=MX ga.gov.au
### 4. Mail Servers(MX Records)
- Command:
   nslookup -type=MX ga.gov.au
  
- Priority 10: sig4gacav.secureintellicentre.net.au
- Priority 20: sig2gacav.secureintellicentre.net.au
  
### 5. Name Servers (NS Records)
- Command:
   nslookup -type=NS ga.gov.au

- ns1.secureintellicentre.net.au

- ns2.secureintellicentre.net.au

- ns3.secureintellicentre.net.au
- 
### 6. TXT Records
- Command:
   nslookup -type=TXT ga.gov.au

### 7. Traceroute
- Command:
   tracert www.ga.gov.au
  
### 8. Ping Test
- Command:
   ping www.ga.gov.au
**Results:**
- Sent: 4 packets

- Received: 4 packets

- Lost: 0%

- Minimum: 11 ms

- Maximum: 14 ms
  
- Average: 12 ms
  
  

## Task 8. Home Internet Connection

### 1. Home internet details

| Detail | Your Information |
|---|---|
| Connection Type | NBN FTTC (Fibre to the Curb) |
| ISP | TPG |
| Advertised Plan Speed | 100 Mbps |
| Router | VX420-G2V |

### 2. Internet Speed Test
I used the Ookla Speedtest website to check my internet connection speed at different times of the day.

| Time      | Download Speed | Upload Speed | Ping |
|-----------|----------------|--------------|------|
| Morning   | 57.41 Mbps | 9.74 Mbps | 45 ms |
| Afternoon | 52.54 Mbps | 8.01 Mbps | 31 ms |
| Evening   | 54.77 Mbps | 10.88 Mbps| 79 ms |

### 3. Discussion

Internet speed can change at different times because of network congestion, the number of people using the internet, connected devices and Wi-Fi signal strength. During busy evening hours, more people may use the network, which can reduce the available speed.

### Screenshot's of the speed test
![Speed Test in Morning](./images/week03-task06-speedtest-morning.jpeg)
- ### speed test in the morning
![Speed Test in Afternoon](./images/week03-task06-speedtest-afternoon.jpeg)
- ### speed test in the afternoon
![Speed Test in Evening](./images/week03-task06-speedtest-evening.jpeg)
- ### speed test in the evening


