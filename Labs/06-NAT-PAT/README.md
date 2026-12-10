# NAT & PAT
### Verification Screenshot
![NAT and PAT Verification](nat-pat-verification.png)
## Overview

This lab focuses on Network Address Translation,
public and private IP addressing, internet connectivity,
and efficient public IP address utilization.

## Lab Objectives

- Configure Static NAT
- Configure Dynamic NAT
- Configure Port Address Translation (PAT)
- Configure NAT inside and outside interfaces
- Create NAT address pools
- Configure ACLs for NAT
- Understand inside local and inside global addresses
- Understand outside local and outside global addresses
- Verify NAT translations
- Troubleshoot NAT and connectivity issues

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- Static NAT
- Dynamic NAT
- Port Address Translation (PAT)
- Access Control Lists (ACLs)
- IPv4 Addressing

## Lab Scenarios

### Scenario 1 - Static NAT
Configure one-to-one mapping between private
and public IP addresses.

### Scenario 2 - Dynamic NAT
Configure a public IP address pool and use
an ACL to identify addresses for translation.

### Scenario 3 - PAT Using an Interface
Configure NAT overload using the outside
interface IP address to provide internet
connectivity for multiple internal hosts.

### Scenario 4 - PAT Using a NAT Pool
Configure NAT overload using a public IP
address pool and verify multiple translations.

## Verification Commands

- `show ip nat translations`
- `show ip nat statistics`
- `show access-lists`
- `show ip interface brief`
- `show ip route`
- `show running-config`
- `ping`
- `traceroute`
