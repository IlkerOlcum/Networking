# Enterprise Network Project

## Overview

This project focuses on designing, implementing,
securing, and troubleshooting an enterprise network
by integrating multiple networking technologies
into a single infrastructure.

## Lab Objectives

- Design a hierarchical enterprise network
- Implement network segmentation using VLANs
- Configure inter-VLAN routing
- Implement network redundancy using RSTP
- Configure EtherChannel for link aggregation
- Implement HSRP for gateway redundancy
- Configure static and dynamic routing
- Implement centralized DHCP and DNS services
- Configure NAT and PAT for internet connectivity
- Implement ACL-based security policies
- Configure Layer 2 security mechanisms
- Deploy corporate and guest wireless networks
- Secure remote management access using SSH
- Verify and troubleshoot end-to-end connectivity

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- VLANs & 802.1Q Trunking
- Inter-VLAN Routing
- STP & RSTP
- EtherChannel (LACP)
- HSRP
- OSPF
- DHCP & DHCP Relay
- DNS
- NAT & PAT
- Access Control Lists (ACLs)
- Port Security
- DHCP Snooping
- Wireless & WLC
- SSH

## Lab Scenarios

### Scenario 1 - Enterprise Network Design
Design a hierarchical network infrastructure
with core, distribution, and access layers.

### Scenario 2 - Network Segmentation
Create separate VLANs for IT, Finance, HR,
Servers, Management, and Guest networks.

### Scenario 3 - Network Redundancy
Implement RSTP, EtherChannel, and HSRP to
improve network availability and fault tolerance.

### Scenario 4 - Routing and Network Services
Configure inter-VLAN routing, OSPF, DHCP,
DHCP relay, and DNS services.

### Scenario 5 - Internet Connectivity
Configure default routing and PAT to provide
internet connectivity for internal networks.

### Scenario 6 - Network Security
Implement ACLs, Port Security, DHCP Snooping,
BPDU Guard, and secure SSH management access.

### Scenario 7 - Wireless Network Deployment
Deploy corporate and guest wireless networks
with separate VLANs and security policies.

### Scenario 8 - Network Testing and Troubleshooting
Verify network connectivity, test redundancy,
validate security policies, and troubleshoot
configuration and connectivity issues.

## Verification Commands

- `show vlan brief`
- `show interfaces trunk`
- `show spanning-tree`
- `show etherchannel summary`
- `show standby brief`
- `show ip route`
- `show ip ospf neighbor`
- `show ip dhcp binding`
- `show ip nat translations`
- `show ip access-lists`
- `show port-security`
- `show ip dhcp snooping`
- `show ip ssh`
- `show ip interface brief`
- `ping`
- `traceroute`
