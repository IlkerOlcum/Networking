# Access Control Lists (ACLs)

### Verification Screenshot
![ACL Verification](acl-verification.png)
## Overview

This lab focuses on network traffic filtering,
access control, network segmentation, and
security policy implementation using Cisco ACLs.

## Lab Objectives

- Configure standard IPv4 ACLs
- Configure extended IPv4 ACLs
- Configure named and numbered ACLs
- Understand wildcard masks
- Apply inbound and outbound ACLs
- Filter traffic based on source and destination IP addresses
- Filter traffic based on protocols and port numbers
- Restrict remote management access
- Understand implicit deny and ACL processing order
- Verify and troubleshoot ACL configurations

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- Standard ACLs
- Extended ACLs
- Named and Numbered ACLs
- TCP, UDP & ICMP
- SSH

## Lab Scenarios

### Scenario 1 - Standard ACL
Configure source-based traffic filtering and
restrict access between different networks.

### Scenario 2 - Extended ACL
Filter traffic based on source and destination
IP addresses, protocols, and port numbers.

### Scenario 3 - Named ACL
Configure named ACLs and modify individual
rules using sequence numbers.

### Scenario 4 - Remote Management Security
Restrict SSH access to network devices using
ACLs applied to VTY lines.

### Scenario 5 - Service-Based Traffic Filtering
Control access to HTTP, HTTPS, FTP, DNS,
and ICMP traffic based on security requirements.

## Verification Commands

- `show access-lists`
- `show ip access-lists`
- `show ip interface`
- `show running-config`
- `show ip ssh`
- `ping`
- `traceroute`
