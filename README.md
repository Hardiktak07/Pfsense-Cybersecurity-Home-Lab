# 🛡️ pfSense Cybersecurity Home Lab



## 🎯 Project Overview

This project is a practical cybersecurity home lab built using VirtualBox, pfSense, Kali Linux and Ubuntu.

The objective is to understand firewall configuration, network segmentation, NAT port forwarding, controlled traffic generation and packet analysis.

## 🖥️ Lab Environment & Network Topology

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Traffic generator / testing machine | 192.168.100.3 |
| pfSense WAN | External firewall interface | 192.168.100.4 |
| pfSense LAN | Internal gateway | 192.168.10.1 |
| Ubuntu | Target / packet analysis machine | 192.168.10.10 |
## 🖥️ Lab Architecture

![pfSense Network Topology](screenshots/mermaid-diagram.png)


## Tools Used

- Oracle VirtualBox
- pfSense
- Kali Linux
- Ubuntu Linux
- Wireshark
- hping3

## Practical Work Completed

🔀 Network Interfaces
- Created separate WAN and LAN virtual networks.
- Configured pfSense WAN and LAN interfaces.
- Configured Ubuntu with a static IPv4 address.
- Set up a shared VirtualBox NAT Network for Kali and pfSense WAN.

- ![pfSense Dashboard](screenshots/pfsense-dashboard.jpeg)

### 2. Firewall Configuration
- Created firewall rules for selected ICMP traffic.
- Configured restricted TCP access to the pfSense WAN interface.
- Explored firewall rule behaviour and traffic filtering.
- ### Firewall Rules
![pfSense Firewall Rules](screenshots/Firewall-rules.jpeg)

### 3. NAT Port Forwarding
- Configured TCP port forwarding on port 8080.
- Forwarded matching traffic from the pfSense WAN interface to Ubuntu.
- Restricted the test source to the Kali machine.
- ### NAT Port Forwarding
![pfSense NAT Port Forwarding](screenshots/NAT-port-forwarding.jpeg)

### 4. Traffic Generation
Used hping3 to generate controlled TCP SYN packets.

### Traffic Generation from Kali Linux

![Kali hping3 Traffic Test](screenshots/Kali-hping-terminal.jpeg)

### 5. Packet Analysis
Used Wireshark on Ubuntu to capture and inspect forwarded TCP traffic.

Observed:
- TCP SYN packets
- TCP RST packets
- Source and destination IP addresses
- ### Packet Analysis on Ubuntu

![Ubuntu Wireshark Packet Capture](screenshots/Wireshark-packet-capture.jpeg)

## 📚 Learning Outcomes

- Understanding WAN and LAN segmentation.
- Practical experience configuring pfSense.
- Understanding firewall rules and NAT.
- Understanding TCP connection initiation.
- Generating controlled network test traffic.
- Capturing and analysing packets using Wireshark.

## 🚀 Future Improvements

- Implement and test firewall blocking rules.
- Configure and document DHCP on pfSense.
- Study SYN flood detection and mitigation in an isolated lab.
- Analyse firewall logs.
- Document before-and-after packet captures.

## ⚠️ Disclaimer

This project is intended for educational purposes in an isolated, personally controlled virtual lab. All traffic testing is performed against lab machines.
