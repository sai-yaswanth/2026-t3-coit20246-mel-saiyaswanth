# Week 06 Tutorial Activities

## Task 1. Complete the Knowledge Test
- I have taken the Knowledge Test


## Task 2. Create Web Pages in OpenWRT

## Files Created

- [index.html](./images/index.html)
- [12348641.html](./images/12348641.html)
- [mystyle.css](./images/mystyle.css)

## Web Page Screenshot

![Web Page](./images/week06-task02-webpage.png)
fig (2a)

## Task 3. Capture HTTP Packets
## Packet Capture Details

| Detail | Result |
|---|---|
| Capture Tool | tcpdump |
| Network Interface | eth0 |
| File Name | http-12348641.pcap |
| Packets Captured | 143 |
| Packets Received by Filter | 143 |
| Packets Dropped by Kernel | 0 |
| File Size | 19589 Bytes |
| Excluded Traffic | TCP Port 22 (SSH) |
## HTTP Packet Capture File
[HTTP Packet Capture](./images/http-12348641.pcap)

### ARP TABLE
![ARP Table](./images/week06-task03-arptable.png)
fig (3a)

## Task 4. Analyse HTTP Packet Capture


## a) HTTP Requests and Responses

| Request Packet | HTTP Request | Response Start Packet | Response | Description |
|---|---|---|---|---|
| 15 | GET /?utm_source=chatgpt.com | 17 | 304 Not Modified | The browser checked whether the cached home page had changed. |
| 24 | GET /?utm_source=chatgpt.com | 26 | 200 OK | The browser successfully requested the home page. |
| 29 | GET /favicon.ico | 30 | 404 Not Found | The browser requested the website icon, which was not available. |
| 34 | GET /12348641.html | 35 | 200 OK | The browser successfully requested my student web page. |
| 38 | GET /href | 39 | 404 Not Found | The browser requested the CSS file using an incorrect path. |
| 65 | GET /?utm_source=chatgpt.com | 67 | 200 OK | The home page was requested again. |
| 74 | GET /12348641.html | 75 | 200 OK | My student web page was requested again. |
| 78 | GET /href | 79 | 404 Not Found | The incorrect stylesheet path was requested again. |
| 113 | GET /http-12348641.pcap?utm_source=chatgpt.com | 115 | 404 Not Found | The browser attempted to download the PCAP file, but it was not available through the web server. |
| 122 | GET /http-12348641.pcap?utm_source=chatgpt.com | 123 | 404 Not Found | Another unsuccessful attempt was made to download the file. |

Some HTTP responses were transferred across multiple TCP
packets. The table identifies the packet containing the
beginning of each response.

## b) Five Address Values

The first HTTP request was identified in packet number 15.

| Address Field | Value |
|---|---|
| Source IP Address | 192.168.56.1 |
| Destination IP Address | 192.168.56.2 |
| Transport Protocol | TCP (6) |
| Source Port Number | 58550 |
| Destination Port Number | 80 |

## c) Date and Time Button

No separate HTTP request for displaying the date and time
appeared in the packet capture. This is because the
JavaScript code runs locally in the browser and retrieves
the current date and time from the computer without
requiring communication with the web server.

## d) HTTP Request Packet Diagram

I selected packet number 34, which contains the HTTP GET
request for my student web page, 12348641.html.

![HTTP Packet Diagram](./images/week06-task04-http.png)
   fig(4a)

- Draw.io File  
[Original Draw.io File](./Images/week6-task4-http.drawio)

### Packet Size Details

| Packet Component | Size |
|---|---|
| Ethernet II Header | 14 Bytes |
| IPv4 Header | 20 Bytes |
| TCP Header | 20 Bytes |
| HTTP Request | 504 Bytes |
| Total Captured Frame | 558 Bytes |

The Ethernet FCS was not included in the captured frame.

### Packet Address Details

| Address Field | Value |
|---|---|
| Source MAC Address | 0A:00:27:00:00:0D |
| Destination MAC Address | 08:00:27:CF:14:47 |
| Source IP Address | 192.168.56.1 |
| Destination IP Address | 192.168.56.2 |
| Source Port Number | 52785 |
| Destination Port Number | 80 |
| Transport Protocol | TCP |
| HTTP Request | GET /12348641.html |

## e) Referer

The Referer value identified in packet 34 is:

http://192.168.56.2/?utm_source=chatgpt.com

The Referer identifies the previous web page from which
the browser navigated to my student web page. Web servers
can use this information to understand where visitors
came from, analyse website traffic and identify user
navigation patterns.

## f) Web Browser Information

The web server received information about my browser
through the User-Agent header.

| Detail | Value |
|---|---|
| Browser Name | Google Chrome |
| Browser Version | 159.0.0.0 |
| Operating System Identifier | Windows NT 10.0 |
| System Architecture | Win64, x64 |
| Rendering Engine Identifier | AppleWebKit/537.36 |
| Preferred Language | en-US |

This information helps web servers understand the browser
environment and provide compatible web content.

## g) HTTP Version and Transport Protocol

| Detail | Value |
|---|---|
| HTTP Version | HTTP/1.1 |
| Transport Protocol | TCP |
| Protocol Number | 6 |
| Server Port | 80 |

HTTP uses TCP in this capture to provide reliable
communication between the browser and web server.

## h) TCP Connection Establishment

TCP uses a three-way handshake to establish a connection
before transferring application data.

| Packet Number | TCP Flag | Time (Seconds) | Description |
|---|---|---|---|
| 7 | SYN | 19.179069 | Client requests a TCP connection. |
| 11 | SYN-ACK | 19.180745 | Server acknowledges the request. |
| 13 | ACK | 19.183188 | Client confirms the connection. |
| 15 | HTTP GET | 19.183249 | HTTP data transfer begins. |

### Time Calculation

Time taken = HTTP request time - SYN packet time

Time taken = 19.183249 - 19.179069

Time taken = 0.004180 seconds

Therefore, the time taken between starting the connection
setup and beginning HTTP data transfer was approximately
4.18 milliseconds.

## i) TCP Acknowledgements

| Packet Number | Description |
|---|---|
| 13 | Client acknowledges the server's SYN-ACK packet. |
| 16 | Server acknowledges the first HTTP request. |
| 18 | Client acknowledges the first part of the HTTP response. |
| 20 | Client acknowledges additional HTTP response data. |
| 36 | Client acknowledges the first part of the student web page response. |

TCP acknowledgements are used to confirm that data has
been received successfully. An acknowledgement identifies
the next byte that the receiver expects to receive.

Acknowledgements are typically sent after receiving data.
Sometimes TCP can delay an acknowledgement or acknowledge
multiple packets together.

## Task 5. View Your Cookies
# Task 5 – View Your Cookies

## Website Visited

Google – https://www.google.com/

## Cookie Information

In this task, I visited Google using Chrome and opened
the Developer Tools by pressing Ctrl + Shift + I.
I selected the Application tab and accessed the Cookies
section under Storage.

I observed several cookies that store information related
to user preferences, account authentication, browser
sessions and website security.

## Cookies Identified

| Cookie Name | Type of Information Stored / Purpose |
|---|---|
| AEC | Helps Google detect fraudulent activity, spam and misuse of its services. |
| SID | Stores protected account and sign-in information used for authentication. |
| HSID | Works with the SID cookie to protect account information and prevent unauthorised activity. |
| NID | Stores user preferences such as preferred language, search settings and SafeSearch preferences. |
| Other Cookies | Additional cookies were present with identifiers such as APISID, SSID, SIDCC and OSID. Their exact contents were not examined. |

## Cookie Properties Observed

| Property | Description |
|---|---|
| Name | Identifies the cookie. |
| Value | Contains stored data or an identifier. |
| Domain | Identifies the domain associated with the cookie. |
| Path | Specifies where the cookie applies within the website. |
| Expires | Indicates when the cookie expires. |
| Size | Indicates the cookie's size in bytes. |
| HttpOnly | Prevents JavaScript from directly accessing the cookie. |
| Secure | Restricts cookie transmission to secure connections. |

## Privacy and Security

Some cookies contain sensitive account and session information.
Sharing their values could create privacy and security risks.
Therefore, I have not included the actual cookie values in
my journal.



## Reference

Google – How Google uses cookies.
https://policies.google.com/technologies/cookies

