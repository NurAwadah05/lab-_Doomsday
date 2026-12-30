# Lab 8 – The Office: Doomsday Device

The Office: Doomsday Device virtual machine 


| Target Machine | The Office: Doomsday Device |
| Network | Host-only Adapter |
| Kali IP Address | 192.168.56.102 |

## Step 1: Network Configuration

Both Kali Linux and the target virtual machine are
configured using a Host-only Adapter in VirtualBox.

Command used:

```bash
ip a
```

The IP address of Kali Linux is 192.168.56.102.

<img width="816" height="272" alt="image" src="https://github.com/user-attachments/assets/ce260792-1d0a-4674-9910-ee161100ca7c" />

Step 3: Network Discovery

Command:

sudo netdiscover -i eth0 -p

Result:

Target IP: 192.168.56.110

MAC Address: 08:00:27:7F:CF:4C

Successfully identified the target machine

<img width="633" height="177" alt="image" src="https://github.com/user-attachments/assets/f89a7ef1-32bd-4f30-bbe6-2ce1761a4ce9" />


Step 4: Connectivity Test

Command:

ping -c 4 192.168.56.110

Results:

Target IP: 192.168.56.110

Packets transmitted: 4

Packets received: 4

Packet loss: 0%

Average response time: 1.646 ms

Successfully established network connectivity between Kali Linux and The Office: Doomsday Device.

<img width="537" height="196" alt="image" src="https://github.com/user-attachments/assets/68966fdc-ba24-4442-a171-ff273128727d" />
