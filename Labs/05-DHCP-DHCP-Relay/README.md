# DHCP & DHCP Relay

### Verification Screenshot
![DHCP Verification](dhcp-verification.png)
## Overview

This lab focuses on automatic IP address assignment,
centralized DHCP services, DHCP relay configuration,
and network connectivity troubleshooting.

## Lab Objectives

- Configure a Cisco router as a DHCP server
- Create and configure DHCP pools
- Configure excluded IP addresses
- Configure default gateway and DNS settings
- Configure DHCP lease duration
- Configure multiple DHCP pools for different VLANs
- Implement DHCP relay using IP helper-address
- Configure router interfaces as DHCP clients
- Verify DHCP address allocation
- Troubleshoot DHCP connectivity issues

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- DHCP
- DHCP Relay
- IPv4 Addressing
- UDP Ports 67 & 68

## Lab Scenarios

### Scenario 1 - Router-Based DHCP Server
Configure a Cisco router as a DHCP server to
automatically assign IP addresses to clients.

### Scenario 2 - DHCP for Multiple VLANs
Configure separate DHCP pools for different VLANs,
including default gateways and DNS settings.

### Scenario 3 - Centralized DHCP & DHCP Relay
Configure a centralized DHCP server and use
IP helper-address to forward DHCP requests
between different networks.

### Scenario 4 - DHCP Client Configuration
Configure a router interface to dynamically
obtain an IP address from a DHCP server.

## Verification Commands

- `show ip dhcp binding`
- `show ip dhcp pool`
- `show ip dhcp conflict`
- `show ip dhcp server statistics`
- `show ip interface brief` 
- `show running-config`
- `ipconfig /all`
- `ipconfig /release`
- `ipconfig /renew`
- `ping`
