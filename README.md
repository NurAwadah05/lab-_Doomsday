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












<img width="957" height="722" alt="image" src="https://github.com/user-attachments/assets/673b714a-0e53-49da-b957-3bc89052464b" />

<img width="566" height="232" alt="image" src="https://github.com/user-attachments/assets/b60f9912-f724-4847-a477-5687ca44d503" />

<img width="950" height="742" alt="image" src="https://github.com/user-attachments/assets/84e7c7c8-1473-42db-b19f-44bfcd4747da" />

<img width="450" height="760" alt="image" src="https://github.com/user-attachments/assets/e2b19d06-7713-4365-a4d4-732cbf6e5abe" />

<img width="622" height="282" alt="image" src="https://github.com/user-attachments/assets/5f13656e-33ac-47e3-bf39-4dee07400324" />

<img width="947" height="677" alt="image" src="https://github.com/user-attachments/assets/372b9ce9-1527-472e-8a8b-769c89905c46" />
