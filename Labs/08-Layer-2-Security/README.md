# Layer 2 Security
### Verification Screenshot
![Layer 2 Security](layer2-security-verification.png)

## Overview

This lab focuses on securing Layer 2 networks,
preventing unauthorized access, mitigating common
switching attacks, and protecting network infrastructure.

## Lab Objectives

- Configure switch port security
- Configure static, dynamic, and sticky MAC addresses
- Configure protect, restrict, and shutdown violation modes
- Implement DHCP Snooping
- Configure trusted and untrusted interfaces
- Implement Dynamic ARP Inspection (DAI)
- Configure BPDU Guard and Root Guard
- Disable unused switch ports
- Disable Dynamic Trunking Protocol (DTP)
- Verify and troubleshoot Layer 2 security configurations

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- BPDU Guard
- Root Guard
- VLANs
- Dynamic Trunking Protocol (DTP)

## Lab Scenarios

### Scenario 1 - Port Security
Configure MAC address restrictions and test
protect, restrict, and shutdown violation modes.

### Scenario 2 - DHCP Snooping
Configure DHCP Snooping to prevent unauthorized
DHCP servers and establish trusted interfaces.

### Scenario 3 - Dynamic ARP Inspection
Configure DAI to validate ARP packets and
mitigate ARP spoofing attacks.

### Scenario 4 - STP Security
Configure BPDU Guard and Root Guard to protect
the spanning tree topology against unauthorized
switches and root bridge manipulation.

### Scenario 5 - Switch Hardening
Disable unused interfaces, assign unused ports
to an isolated VLAN, and disable DTP to reduce
the Layer 2 attack surface.

## Verification Commands

- `show port-security`
- `show port-security interface`
- `show port-security address`
- `show ip dhcp snooping`
- `show ip dhcp snooping binding`
- `show ip arp inspection`
- `show ip arp inspection statistics`
- `show spanning-tree inconsistentports`
- `show interfaces status`
- `show interfaces switchport`
- `show running-config`
