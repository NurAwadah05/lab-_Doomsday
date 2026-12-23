# lab_8-Doomsday

## Network Configuration

The network adapters were configured using Host-only and NAT connections.

| Virtual Machine | Adapter 1 | Adapter 2 |
|---|---|---|
| Kali Linux | Host-only | Disabled |
| Doomsday Server | Host-only | NAT |
| Control Server | Host-only | NAT |

All three virtual machines were connected to the same VirtualBox Host-only Ethernet Adapter.

The network cables were confirmed to be connected.

## IP Address Identification

The Kali Linux IP address was checked using:

```bash
ip -br addr
```

The following IP address was identified:

```text
eth0    UP    192.168.56.102/24
```

The routing information was verified using:

```bash
ip route
```

Output:

```text
192.168.56.0/24 dev eth0 proto kernel scope link src 192.168.56.102 metric 100
```

<img width="647" height="147" alt="image" src="https://github.com/user-attachments/assets/1d947887-e308-4ddb-b2fe-6cee6757a689" />

## Network Discovery and Connectivity Testing

According to the Doomsday CTF lab requirements, both virtual machines must be connected to a Host-only network and must be able to use the following IP addresses:

- 192.168.56.105
- 192.168.56.107

Connectivity testing was performed from Kali Linux to verify the accessibility of both target servers.

### Testing Doomsday Server

Command:

```bash
ping -c 4 192.168.56.107
```

Output:

```text
4 packets transmitted, 0 received, 100% packet loss, time 3073ms
```

The Doomsday Server did not respond to the ICMP requests. The connectivity test resulted in 100% packet loss.

### Testing Control Server

Command:

```bash
ping -c 4 192.168.56.105
```

Output:

```text
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 1.446/1.685/2.124/0.271 ms
```
<img width="582" height="325" alt="image" src="https://github.com/user-attachments/assets/c8b0cd7f-99a9-4d72-931f-356ce83d6ca3" />

### Network Neighbour Discovery

Command:

```bash
ip neigh
```

Output:

```text
192.168.56.109 dev eth0 lladdr 08:00:27:30:92:a5 STALE
192.168.56.107 dev eth0 lladdr 08:00:27:c4:fb:18 STALE
192.168.56.105 dev eth0 lladdr 08:00:27:30:92:a5 REACHABLE
192.168.56.100 dev eth0 lladdr 08:00:27:f2:cf:ed STALE
```

The neighbour table showed that IP addresses 192.168.56.105 and 192.168.56.109 were associated with the same MAC address.

The IP address 192.168.56.105 was marked as REACHABLE, confirming recent network communication with the Control Server.

### Connectivity Results

| Machine | IP Address | Packet Loss | Status |
|---|---|---|---|
| Control Server | 192.168.56.105 | 0% | Successful |
| Doomsday Server | 192.168.56.107 | 100% | No response |

<img width="492" height="125" alt="image" src="https://github.com/user-attachments/assets/e02db9da-04a4-49c1-836b-8c6406ff1b86" />

## Port Scanning

Nmap was used to identify open TCP ports and available network services on the Control Server.

### Command

```bash
nmap 192.168.56.105
```

### Output

```text
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-23 11:18 +0800
Nmap scan report for 192.168.56.105
Host is up (0.00086s latency).
Not shown: 997 closed tcp ports (reset)
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
110/tcp open  pop3
MAC Address: 08:00:27:30:92:A5 (Oracle VirtualBox virtual NIC)

Nmap done: 1 IP address (1 host up) scanned in 0.59 seconds
```

### Scan Results

| Port | Protocol | Service | State |
|---|---|---|---|
| 22 | TCP | SSH | Open |
| 80 | TCP | HTTP | Open |
| 110 | TCP | POP3 | Open |

- SSH (Port 22): Remote access service.
- HTTP (Port 80): Web server service.
- POP3 (Port 110): Commonly associated with email retrieval.

<img width="547" height="222" alt="image" src="https://github.com/user-attachments/assets/c2f82a3a-0a74-494e-80f8-760266be1e6a" />

## Service Enumeration

Service enumeration was performed using Nmap to identify the software and versions running on the open ports of the Control Server.

### Command

```bash
nmap -sV 192.168.56.105
```

### Service Enumeration Results

| Port | Service | Version | State |
|---|---|---|---|
| 22/tcp | SSH | OpenSSH 7.9p1 Debian 10+deb10u1 | Open |
| 80/tcp | HTTP | Apache httpd 2.4.38 | Open |
| 110/tcp | Possible POP3 | Unknown | Open |

### Additional Information

| Parameter | Result |
|---|---|
| Target IP Address | 192.168.56.105 |
| Operating System | Linux (Nmap service information) |
| MAC Address | 08:00:27:30:92:A5 |
| Network Adapter | Oracle VirtualBox virtual NIC |
| Closed TCP Ports | 997 |
| Open TCP Ports | 3 |
| Scan Duration | 171.13 seconds |

### POP3 Service Identification

During service enumeration, Nmap received the following response from port 110:

```text
+OK POP3 server ready
```

The service also returned the following response to several probes:

```text
-ERR
```

Although the service returned a POP3-related banner, Nmap was unable to identify the exact software or version running on port 110.
<img width="865" height="665" alt="image" src="https://github.com/user-attachments/assets/be200ec3-c0c6-431c-933c-0efd8312f93f" />


## Web Application Enumeration

Based on the Nmap service enumeration results, port 80 was identified as an open HTTP service running Apache httpd 2.4.38.

The web application was accessed using Firefox in Kali Linux.

### Target URL

```text
http://192.168.56.105
```

### Observation

The Doomsday web application successfully displayed its main interface with the following heading:

```text
TIME UNTIL DOOMSDAY DEVICE IS ACTIVATED
```

However, the countdown section displayed the following message:

```text
SYNCING WITH SERVER...
```

The countdown timer was not displayed during the observation.

<img width="957" height="722" alt="image" src="https://github.com/user-attachments/assets/673b714a-0e53-49da-b957-3bc89052464b" />


## HTTP Response Analysis

Curl was used to retrieve HTTP response headers from the Control Server to investigate the web server behaviour.

### Command

```bash
curl -I --max-time 15 http://192.168.56.105
```

### Output

```text
curl: (28) Operation timed out after 15002 milliseconds with 0 bytes received
```

### Results

| Parameter | Result |
|---|---|
| Target IP Address | 192.168.56.105 |
| HTTP Method | HEAD |
| Timeout Limit | 15 seconds |
| Received Data | 0 bytes |
| HTTP Response | Not Received |
| Request Status | Timed Out |
| Curl Error Code | 28 |

<img width="658" height="75" alt="image" src="https://github.com/user-attachments/assets/39972150-7fa0-496e-9cb9-58ac4c7f7bc5" />


Although port 80 was identified as open during Nmap scanning and the web application interface was accessible through Firefox, the HTTP HEAD request failed to retrieve a response within the specified timeout period.

The exact cause of the HTTP timeout could not be determined.




## HTTP Request and Timeout Testing

Further HTTP testing was performed using Curl in verbose mode to investigate the communication between Kali Linux and the Control Server.

### Command

```bash
curl -v --max-time 30 http://192.168.56.105
```


### Results

| Parameter | Result |
|---|---|
| Source IP Address | 192.168.56.102 |
| Target IP Address | 192.168.56.105 |
| Destination Port | 80 |
| TCP Connection | Successful |
| HTTP Method | GET |
| HTTP Request | Successfully Sent |
| HTTP Response | Not Received |
| Received Data | 0 bytes |
| Timeout Duration | 30.002 seconds |
| Curl Error Code | 28 |

<img width="805" height="235" alt="image" src="https://github.com/user-attachments/assets/9c9427a1-ff46-4ca4-89b5-25738f76ea3d" />


The TCP connection between Kali Linux and the Control Server was successfully established on port 80.

The HTTP GET request was successfully transmitted. However, no response was received from the web server within the specified timeout period.

This confirmed that the HTTP port was reachable, but the web server did not return a response during this test.

The exact cause of the HTTP response failure remained undetermined.

This issue limited further web application enumeration.



## JavaScript Analysis

Further web application enumeration was performed by retrieving the JavaScript resource responsible for the Doomsday countdown functionality.

### Command

```bash
curl --max-time 30 http://192.168.56.105/resources/countdown.js
```

### Results

The JavaScript file was successfully retrieved from the Control Server.

The file contained a function named:

```javascript
function countDownUpdate()
```

The function retrieves the current countdown value from an HTML element:

```javascript
$currenttime = document.getElementById("time").value;
```

The countdown value is converted into hours, minutes and seconds:

```javascript
$hours = Math.floor($currenttime / 3600);
$mins = Math.floor($currenttime / 60 % 60);
$secs = Math.floor($currenttime % 60);
```

When the countdown reaches zero, the application displays the following message:

```text
Doomsday Device Activated
```

The JavaScript also contains the following console message:

```javascript
console.log('If you are seeing this then either count is null or the timer has run out of time!');
```

The countdown function is executed every 1,000 milliseconds:

```javascript
setInterval(function(){ countDownUpdate(); }, 1000);
```

### JavaScript Analysis Results

| Parameter | Result |
|---|---|
| Target IP Address | 192.168.56.105 |
| Resource Path | /resources/countdown.js |
| File Type | JavaScript |
| File Retrieval | Successful |
| Function Identified | countDownUpdate() |
| Update Interval | 1 second |
| Countdown Functionality | Identified |
| Vulnerability | Not Confirmed |

<img width="927" height="676" alt="image" src="https://github.com/user-attachments/assets/9b554369-3f93-4ec7-8294-da0e53858f37" />


The JavaScript analysis successfully identified the client-side countdown mechanism used by the Doomsday web application.

Although previous HTTP requests to the main page experienced timeouts, the JavaScript resource remained accessible.



## POP3 Banner Verification

Further service verification was performed using Netcat to examine the service running on port 110 of the Control Server.

### Command

```bash
nc -nv -w 10 192.168.56.105 110
```

### Output

```text
+OK POP3 server ready
```

| Parameter | Result |
|---|---|
| Target IP Address | 192.168.56.105 |
| Port | 110 |
| Protocol | TCP |
| Tool | Netcat |
| Connection | Successful |
| Service Banner | +OK POP3 server ready |
| Software Version | Unknown |



The connection to port 110 was successfully established using Netcat.

The server returned a POP3-related banner, which was consistent with the previous Nmap service enumeration results.

However, the exact software and version running on port 110 could not be determined.

No authentication, exploitation or unauthorized access was performed during this verification.

<img width="375" height="96" alt="Screenshot 2026-12-23 115635" src="https://github.com/user-attachments/assets/ee735e7b-e14c-4a28-833e-b5af9176533f" />




Several technical challenges were encountered throughout the Doomsday CTF lab:

- The Doomsday Server at 192.168.56.107 did not respond to ICMP requests.
- The web application displayed the "SYNCING WITH SERVER..." message.
- HTTP HEAD requests timed out after 15 seconds.
- HTTP GET requests timed out after 30 seconds despite successful TCP connections.
- The exact software version running on port 110 could not be identified.
- Further investigation was limited by unresolved connectivity and HTTP response issues.

Despite these challenges, several reconnaissance and enumeration activities were successfully completed.


## Final Lab Status

| Activity | Status |
|---|---|
| Virtual Machine Setup | Completed |
| Host-only Network Configuration | Completed |
| DHCP Configuration Verification | Completed |
| IP Address Identification | Completed |
| Routing Verification | Completed |
| Network Discovery | Completed |
| Control Server Connectivity | Successful |
| Doomsday Server Connectivity | No ICMP Response |
| Port Scanning | Completed |
| Service Enumeration | Completed |
| Web Application Enumeration | Partially Completed |
| HTTP Response Analysis | Performed - Timeout |
| HTTP Request Testing | Performed - Timeout |
| JavaScript Analysis | Completed |
| POP3 Banner Verification | Completed |
| Vulnerability Identification | Not Confirmed |
| Initial Access | Not Achieved |
| Privilege Escalation | Not Achieved |
| User Flag | Not Obtained |
| Root Flag | Not Obtained |
| CTF Challenge | Partially Completed |


The VulnHub Doomsday: 1 CTF lab was partially completed using Kali Linux and Oracle VirtualBox.

The virtual machine setup, network configuration, network discovery, port scanning and service enumeration were successfully performed.

The Control Server at 192.168.56.105 was accessible, and three open TCP ports were identified: SSH (22), HTTP (80) and a POP3-related service (110).

The Doomsday web application interface was accessible through Firefox. However, the countdown remained in the synchronization state, and subsequent HTTP requests experienced timeouts.

The countdown JavaScript file was successfully retrieved and analysed. The POP3-related service banner was also successfully verified using Netcat.

Due to unresolved connectivity and web application response issues, the investigation could not progress beyond the enumeration stage.

No initial access, privilege escalation or flags were obtained.

Nevertheless, this lab provided practical experience in network reconnaissance, service enumeration, HTTP analysis, JavaScript analysis, banner verification and network troubleshooting.





