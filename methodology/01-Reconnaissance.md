# Network Discovery: 
### Command= netdiscover 192.168.1.1/24
![Network Discovery](Reconnaissance1.png)

Discovered Host: 192.168.1.21

## Port & Service Enumeration:
### Command= nmap -sV 192.168.1.21
![Port and Service Enumeration](Reconnaissance2.png)
Discovered Host: 192.168.1.21

Detected Services:

- Port 3389/tcp (msrdp) – Remote Desktop Protocol

- OS Detected: Windows (likely XP/7 based on service signatures)
