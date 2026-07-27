#  Vulnerability Assessment and Penetration Testing (VAPT)

#  Overview

This project demonstrates the complete lifecycle of a **Vulnerability Assessment and Penetration Testing (VAPT)** engagement on a simulated Windows environment.

The assessment focused on discovering vulnerabilities, validating them through controlled exploitation, performing post-exploitation activities, and recommending mitigation strategies.

The primary vulnerability identified was **BlueKeep (CVE-2019-0708)**, which was successfully exploited using the **Metasploit Framework**, resulting in a Meterpreter session and demonstrating the security risks of unpatched Remote Desktop Services.

> ⚠️ **Disclaimer:** This project was conducted only in an isolated virtual lab for educational purposes. No unauthorized systems were targeted.


#  Objectives

-  Discover live hosts
-  Enumerate open ports and services
-  Detect operating systems
-  Perform vulnerability assessment
-  Exploit discovered vulnerabilities
-  Conduct post-exploitation
-  Simulate data exfiltration
-  Recommend mitigation strategies


#  Lab Environment

| Component | Description |
|-----------|-------------|
|  Kali Linux | Attacker Machine |
|  Vulnerable Windows Machine | Target System |
|  VirtualBox | Virtualization Platform |
|  Local Virtual Network | Isolated Testing Environment |


#  Tools Used

-  Kali Linux
-  Nmap
-  Nessus Essentials
-  Metasploit Framework
-  Searchsploit
-  Meterpreter
-  winPEAS


#  Skills Demonstrated

- Vulnerability Assessment
- Penetration Testing
- Network Reconnaissance
- Service Enumeration
- Exploit Validation
- Metasploit Framework
- Privilege Enumeration
- Persistence Techniques
- Data Exfiltration Simulation
- Security Reporting

  ---
