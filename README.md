# Lab 8 – The Office: Doomsday Device

## Lab Environment

This lab is conducted using The Office: Doomsday Device virtual machine in an isolated network environment.

**Lab Source:** https://www.vulnhub.com/entry/the-office-doomsday-device,627/

| Component | Details |
|---|---|
| Target Machine | The Office: Doomsday Device |
| Attacker Machine | Kali Linux |
| Virtualisation Platform | Oracle VirtualBox |
| Network | Host-only Adapter |
| Kali IP Address | 192.168.56.102 |
| Target IP Address | 192.168.56.110 |

---

## Step 1: Network Configuration

Both Kali Linux and the target virtual machine were configured using a Host-only Adapter in VirtualBox.

**Command used:**

```bash
ip a
```

**Result:**

The IP address of Kali Linux is `192.168.56.102`.

<img width="816" height="272" alt="Kali Linux IP Configuration" src="https://github.com/user-attachments/assets/ce260792-1d0a-4674-9910-ee161100ca7c" />

---

## Step 2: Network Discovery

Netdiscover was used in passive mode to identify the target machine within the virtual network.

**Command used:**

```bash
sudo netdiscover -i eth0 -p
```

**Results:**

| Information | Details |
|---|---|
| Target IP Address | 192.168.56.110 |
| MAC Address | 08:00:27:7F:CF:4C |

The target machine was successfully identified by matching its MAC address with the VirtualBox network configuration.

<img width="633" height="177" alt="Network Discovery Result" src="https://github.com/user-attachments/assets/f89a7ef1-32bd-4f30-bbe6-2ce1761a4ce9" />

---

## Step 3: Connectivity Test

A ping test was performed to verify network connectivity between Kali Linux and the target machine.

**Command used:**

```bash
ping -c 4 192.168.56.110
```

**Results:**

| Information | Result |
|---|---|
| Target IP Address | 192.168.56.110 |
| Packets Transmitted | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Average Response Time | 1.646 ms |

Network connectivity between Kali Linux and The Office: Doomsday Device was successfully established.

<img width="537" height="196" alt="Successful Ping Test" src="https://github.com/user-attachments/assets/68966fdc-ba24-4442-a171-ff273128727d" />

---

## Step 4: Port Scanning

Nmap was used to identify open ports and available network services on the target machine.

**Command used:**

```bash
nmap -n 192.168.56.110
```

**Results:**

| Port | State | Service |
|---|---|---|
| 21/tcp | Open | FTP |
| 22/tcp | Filtered | SSH |
| 80/tcp | Open | HTTP |

The scan identified two open ports and one filtered port on the target machine.

<img width="536" height="217" alt="Nmap Port Scanning Results" src="https://github.com/user-attachments/assets/6d0849d8-c8d5-48d4-8beb-5e21da34bdac" />

---

## Step 5: Service Version Detection

A service version scan was performed to identify the software and versions running on the target machine.

**Command used:**

```bash
nmap -n -sV 192.168.56.110
```

**Results:**

| Port | State | Service | Version |
|---|---|---|---|
| 21/tcp | Open | FTP | vsftpd 3.0.3 |
| 22/tcp | Filtered | SSH | Unknown |
| 80/tcp | Open | HTTP | Apache 2.4.29 (Ubuntu) |

The scan successfully identified the FTP and HTTP service versions. The SSH service version could not be determined because the port was filtered.

<img width="780" height="257" alt="Nmap Service Version Detection" src="https://github.com/user-attachments/assets/3e9506ff-daa1-4390-8857-6e87f5de7fa1" />

---

## Step 6: HTTP Header Inspection

The curl command was used to inspect the HTTP response headers of the target web server.

**Command used:**

```bash
curl -I http://192.168.56.110
```

**Results:**

| Information | Details |
|---|---|
| HTTP Status | 200 OK |
| Web Server | Apache 2.4.29 |
| Operating System Indicated | Ubuntu |
| Content Type | text/html |
| Content Length | 2819 bytes |

The server returned HTTP 200 OK, confirming that the web server was accessible.

<img width="395" height="207" alt="HTTP Header Inspection" src="https://github.com/user-attachments/assets/d95ac885-836c-4cd2-bc40-ced343fa798e" />

---

## Step 7: Website Inspection

The target website was accessed using Firefox in Kali Linux to inspect its visible content.

**Command used:**

```bash
firefox http://192.168.56.110
```

**Results:**

| Information | Details |
|---|---|
| Company Name | Dunder Mifflin Paper Company |
| Website Status | Under Construction |
| Displayed Message | Coming Christmas 2020! |
| Connection Protocol | HTTP |

The website was successfully accessed and displayed the Dunder Mifflin Paper Company homepage with an "Under Construction" message.


<img width="991" height="726" alt="Dunder Mifflin Website Homepage" src="https://github.com/user-attachments/assets/e7f6cb60-5b3c-42a8-9f71-2d47b0a791a9" />

---

## Step 8: HTML Source Inspection

The HTML source code of the target website was inspected to identify hidden information.

**Command used:**

```bash
curl -s http://192.168.56.110
```

**Results:**

| Information | Details |
|---|---|
| Background Image | background.png |
| Hidden Information | HTML comment |
| Suspected Encoding | Base64 |
| Location | End of the HTML source code |

A long encoded string was discovered inside an HTML comment. Although the information was not visible on the webpage, it could be viewed through the HTML source code.

This demonstrates that HTML comments should not be used to store sensitive information.


<img width="898" height="288" alt="Hidden Encoded String in HTML Source" src="https://github.com/user-attachments/assets/33751eec-eedd-4136-974d-8ca2f8d2bc39" />

---

## Step 9: Accessing CyberChef

CyberChef was used to analyse the encoded information discovered in the HTML source code.

Since Kali Linux was configured with a Host-only Adapter without internet access, CyberChef was accessed using the Windows host machine.

**Tool Information:**

| Information | Details |
|---|---|
| Tool | CyberChef |
| Platform | Windows |
| Browser | Google Chrome |
| Website | https://gchq.github.io/CyberChef/ |
| Purpose | Data decoding and analysis |


## Step 10: Base64 Decoding

The encoded information discovered in the HTML comment was analysed using CyberChef.

**Tool used:** CyberChef

**Operation used:** From Base64

**Results:**

| Information | Details |
|---|---|
| Input | Base64 encoded string |
| Operation | From Base64 |
| Output | Morse code |

The Base64 string was successfully decoded. The resulting output contained dots, dashes and slashes, indicating Morse code.

<img width="1030" height="832" alt="Screenshot 2026-12-30 212417" src="https://github.com/user-attachments/assets/488465b1-c350-4e46-8ef8-faf5ca576cd4" />


---

## Step 11: Morse Code Decoding

The Morse code obtained from the previous step was further analysed using CyberChef.

**Tool used:** CyberChef

**Operations used:**

- From Base64
- From Morse Code

**Results:**

| Information | Details |
|---|---|
| Input | Encoded information |
| Decoding Method | Base64 and Morse Code |
| Output | Readable text |
| Flag Identified | DWIGHTFLAG1 |
| Status | Successfully discovered |

The encoded information was successfully converted into readable text, revealing the first flag of The Office: Doomsday Device challenge.

<img width="1053" height="531" alt="Screenshot 2026-12-30 212808" src="https://github.com/user-attachments/assets/ee1a0969-ca1e-4ab0-b7e0-c30a54282d9c" />

## Step 12: Web Service Inspection on Port 65533

The web service running on port 65533 was accessed using Firefox in Kali Linux to inspect its accessibility.

**URL used:**

```text
http://192.168.56.110:65533
```

**Results:**

| Information | Details |
|---|---|
| Target IP Address | 192.168.56.110 |
| Port | 65533 |
| HTTP Status | 403 Forbidden |
| Web Server | Apache 2.4.29 |
| Operating System Indicated | Ubuntu |
| Access Status | Restricted |

The web server returned a 403 Forbidden response, indicating that the service was running but access to the requested resource was restricted.


<img width="628" height="185" alt="image" src="https://github.com/user-attachments/assets/35f50cad-b090-4ba9-afb5-10e6e2d3edf9" />

---

## Step 13: Directory Enumeration on Port 65533

Gobuster was used to identify hidden directories on the web server running on port 65533.

**Command used:**

```bash
gobuster dir -u http://192.168.56.110:65533 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

**Results:**

| Directory | Status Code | Description |
|---|---|---|
| /secret/ | 301 | Moved Permanently |
| /server-status | 403 | Forbidden |

The directory enumeration successfully identified a hidden directory named `/secret/`.

The HTTP 301 response indicated that the server redirected the request to the `/secret/` directory.

**Finding:**

The `/secret/` directory was identified for further investigation.


<img width="883" height="367" alt="image" src="https://github.com/user-attachments/assets/4ce1e660-ead0-4f9e-8474-ca18ad6b0fbf" />


## Step 14: Accessing the Secret Directory

The hidden `/secret/` directory was accessed using the curl command to inspect its content and identify hidden information.

**Command used:**

```bash
curl -i http://192.168.56.110:65533/secret/
```

**Results:**

| Information | Details |
|---|---|
| Target IP Address | 192.168.56.110 |
| Port | 65533 |
| Directory | /secret/ |
| HTTP Status | 200 OK |
| Web Server | Apache 2.4.29 (Ubuntu) |
| Content Type | text/html |
| Flag | 0a9025f72493da059a26db3acb0e2c42 |
| Status | Successfully Discovered |

The server returned an HTTP 200 OK response, confirming that the directory was successfully accessed.

The HTML response contained a congratulatory message, a Schrute Buck image and the second flag of the challenge.

<img width="388" height="192" alt="image" src="https://github.com/user-attachments/assets/c9a922aa-a4b4-44e1-9f2c-50b67b0944c0" />

**Flag 2:**

```text
0a9025f72493da059a26db3acb0e2c42
```

This demonstrates how directory enumeration can reveal hidden web resources containing sensitive challenge information.


<img width="865" height="467" alt="image" src="https://github.com/user-attachments/assets/3145366f-354a-4609-8792-dfc157e47dc3" />

---

## Step 15: Directory Enumeration on Port 80

Gobuster was used to identify accessible and restricted directories on the main web server.

**Command used:**

```bash
gobuster dir -u http://192.168.56.110 -w /usr/share/wordlists/dirb/common.txt --exclude-length 0
```

**Results:**

| Directory | Status Code | Description |
|---|---|---|
| .htaccess | 403 | Forbidden |
| .hta | 403 | Forbidden |
| .htpasswd | 403 | Forbidden |
| index.html | 200 | OK |
| robots.txt | 200 | OK |
| server-status | 403 | Forbidden |

The directory enumeration successfully identified `robots.txt`, which was accessible on the main website.


<img width="816" height="441" alt="image" src="https://github.com/user-attachments/assets/274ce5e9-0966-4402-95a5-cf118394dc3b" />


## Step 16: Inspecting robots.txt

The robots.txt file was inspected using curl to identify additional paths listed by the web server.

**Command used:**

```bash
curl -i http://192.168.56.110/robots.txt
```

**Results:**

| Information | Details |
|---|---|
| Target IP Address | 192.168.56.110 |
| HTTP Status | 200 OK |
| Web Server | Apache 2.4.29 (Ubuntu) |
| File | robots.txt |
| Content Type | text/plain |
| Discovered Path | /nothingtoseehere |

**Content of robots.txt:**

```text
User-agent: *
Disallow: /nothingtoseehere
```

The robots.txt file revealed a disallowed path named `/nothingtoseehere`.

This path was identified for further investigation.

<img width="372" height="222" alt="image" src="https://github.com/user-attachments/assets/c4d3793a-d277-46ca-9500-f406e7945a48" />

---
## Step 18: Deep Directory Enumeration on Port 80

A deeper directory enumeration was performed using Gobuster with the `directory-list-2.3-medium.txt` wordlist to identify additional hidden directories on the main web server.

**Command used:**

```bash
gobuster dir -u http://192.168.56.110:80 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

**Results:**

| Directory | Status Code | Description |
|---|---|---|
| /nick/ | 301 | Moved Permanently |
| /staffblog/ | 301 | Moved Permanently |
| /server-status | 403 | Forbidden |

The enumeration successfully identified two additional directories, `/nick/` and `/staffblog/`.

Both directories returned HTTP 301 responses, indicating redirection to their respective directory URLs.

These directories were identified for further investigation as part of the CTF challenge.

<img width="885" height="372" alt="image" src="https://github.com/user-attachments/assets/972a8353-89cf-4bbc-b4b3-3d8dc0a9fb05" />

## Step 19: Staff Blog Directory Enumeration

Accessed the `/staffblog/` directory and discovered an exposed document.

**URL:**
`http://192.168.56.110/staffblog/`

**Discovered File:**
- `CreedThoughts.doc`
- File size: 14 KB
- Last modified: 30 November 2020
- 
<img width="416" height="196" alt="image" src="https://github.com/user-attachments/assets/250334a4-f0c3-41fc-81cd-81eed7d3d8f4" />

## Step 20: Identify the Downloaded Document

Used the `file` command to identify the downloaded document.

**Command:**
`file CreedThoughts.doc 'CreedThoughts(1).doc'`

**Result:**
Both files were identified as Microsoft Word OLE Compound Document files.

<img width="881" height="197" alt="image" src="https://github.com/user-attachments/assets/cd3443b4-bb8a-47b1-b4bf-773de7600159" />

## Step 21: Extract Text from CreedThoughts.doc

Used `strings` with the `-el` option to extract readable UTF-16LE text.

**Command:**
`strings -el CreedThoughts.doc`

**Findings:**
- Discovered Creed's blog entries.
- Found a password-related hint stating that three digits were added to the end of a password.
- Discovered Flag 3.

**Flag 3:**
`50f1ff7bc72bb24c0082be83a8b8c497`


<img width="920" height="751" alt="image" src="https://github.com/user-attachments/assets/5d5aaf91-22e6-438e-81a3-cc76963740df" />

<img width="932" height="325" alt="image" src="https://github.com/user-attachments/assets/5221913a-ae10-4b82-87bc-131b638bf5df" />

## Step 22: Nick Directory Enumeration

After completing the staff blog investigation, I continued directory enumeration and discovered the `/nick/` directory on the target web server.

**URL:**
`http://192.168.56.110/nick/`

**Finding:**
- Accessed the Nick directory using Firefox.
- Discovered the `nick.pcap` packet capture file.
- Downloaded the file for further network traffic analysis.

**Observation:**

The PCAP file may contain useful information about network communications related to Nick. Further analysis will be performed to identify additional clues and Flag 4.

**Downloaded File:**
`nick.pcap`

<img width="382" height="188" alt="image" src="https://github.com/user-attachments/assets/a7aded3a-4281-4ecd-a262-6cb14153f37c" />

## Step 23: Identify Nick's Packet Capture

Located a packet capture file in the Downloads directory.

**File:** `nick.pcap`

**Command:**
`file nick.pcap`

**Result:**
PCAP capture file, version 2.4, Ethernet format.


<img width="951" height="230" alt="image" src="https://github.com/user-attachments/assets/9432b0a1-01c0-4c7f-8740-76c1e1e4bb36" />


## Step 24: FTP Traffic Analysis

Used Wireshark's Follow TCP Stream feature to inspect FTP communication.

**Important Findings:**
- Successful FTP login.
- Directory listing request.
- File transfer request: `RETR new_identity`.

## Step 25: FTP Login

Connected to the target FTP server.

**Command:**
`ftp 192.168.56.110`

**Credentials:**
- Username: `creed`
- Password: `creed223`

Successfully logged in to the FTP server.

<img width="325" height="202" alt="Screenshot 2026-12-31 101433" src="https://github.com/user-attachments/assets/fdd496c0-cc0e-486b-8f46-e7af7186685e" />

## Step 26: FTP Directory Enumeration

Listed the FTP directory contents.

**Command:**
`ls -la`

**Discovered Files:**
- `archive.zip`
- `reminder.txt`
  
<img width="592" height="403" alt="Screenshot 2026-12-31 101527" src="https://github.com/user-attachments/assets/c4b70b19-cd44-4c3b-a332-8a7727a59b44" />

## Step 27: Download FTP Files

Downloaded both files from the FTP server.

**Commands:**
- `get archive.zip`
- `get reminder.txt`

Both files were successfully downloaded to the Kali Downloads directory.

<img width="948" height="120" alt="Screenshot 2026-12-31 101613" src="https://github.com/user-attachments/assets/70cb9d87-7465-41b0-bbae-4053303bd8a8" />

<img width="942" height="136" alt="Screenshot 2026-12-31 101628" src="https://github.com/user-attachments/assets/931e2d2c-bddb-4ecb-bc60-76bd2ef6e97b" />

## Step 28: Read reminder.txt and Discover Flag 4

Read the reminder file.

**Command:**
`cat reminder.txt`

**Findings:**
- Discovered a password hint for `archive.zip`.
- The hint mentioned Michael laughing and Pam being offended.
- Successfully discovered Flag 4.

**Flag 4:**
`4955cbee5a6a5a48ce79624932bd1374`

<img width="953" height="120" alt="Screenshot 2026-12-31 101844" src="https://github.com/user-attachments/assets/7a4f80b0-078e-499f-a78a-ba0de7b386b8" />
