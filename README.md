# Lab 8 – The Office: Doomsday Device

## Lab Environment

This lab is conducted using The Office: Doomsday Device virtual machine in an isolated network environment.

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

Both Kali Linux and the target virtual machine are configured using a Host-only Adapter in VirtualBox.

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
