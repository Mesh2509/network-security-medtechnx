# Network Security: Secure Network Design for MedTechnX Ltd.

Design, implementation and security hardening of an enterprise network for a fictional UK healthcare technology company (180 staff, 6 departments plus a training lab and conference room). Built and tested in **Cisco Packet Tracer** for the University of Warwick (WMG) MSc Cybersecurity Engineering module **WM9PD Network Security**.

> Coursework project. Full report and the Packet Tracer file are included below.

## Network topology

![Network topology](assets/network-topology.png)

## What I built

- **Addressing:** VLSM subnetting of `172.16.10.0/23` for departments, servers, wireless and DMZ segments
- **Routing:** OSPF across two routers and a multilayer switch
- **Zones of trust:** Internal, DMZ and External, with public-facing web, email and DNS servers isolated in the DMZ
- **Services:** DHCP, DNS, web, email and file servers, plus wireless access
- **Security controls:**
  - Zone-Based Policy Firewall (ZPF) between the three zones
  - ACLs enforcing department-to-department access rules (for example, Finance cannot reach Executive Management, IT can reach everything)
  - AAA with RADIUS and SSH-only management access
  - Basic device hardening
- **Verification:** SSH authentication tests, per-department access tests, server access tests and restricted-communication tests

## Files

- [Full coursework report (PDF)](report/Network_Security_Assessment_Report.pdf)
- [Packet Tracer file (.pkt)](packet-tracer/Network_Security_Assessment.pkt), open with Cisco Packet Tracer

## Tools

Cisco Packet Tracer, OSPF, VLSM, ZPF, ACLs, AAA/RADIUS, SSH, DHCP, DNS

## Author

Prathamesh Apsingekar, MSc Cybersecurity Engineering, University of Warwick
[LinkedIn](https://www.linkedin.com/in/prathameshapsingekar) | [TryHackMe](https://tryhackme.com/p/Phoenixx25)
