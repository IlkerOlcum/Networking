# Spanning Tree Protocol (STP & RSTP)
## Network Topology

![STP, RSTP and Layer 2 Security](STP-RSTP-Security.png)
## Overview

This lab focuses on Layer 2 redundancy, loop prevention, and spanning tree optimization in switched networks.


## Lab Objectives

- Configure STP and Rapid PVST+
- Configure primary and secondary root bridges
- Modify bridge priority and path cost
- Identify root, designated, and alternate ports
- Configure PortFast
- Configure BPDU Guard and Root Guard
- Test redundancy and network convergence
- Troubleshoot spanning tree issues
 
## Technologies

- Cisco IOS
- Cisco Packet Tracer
- STP (IEEE 802.1D)
- RSTP (IEEE 802.1w)
- Rapid PVST+



## Lab Scenarios

### Scenario 1 - STP Configuration
Configure root bridge election, bridge priority,
path cost, and port roles.

### Scenario 2 - RSTP Configuration
Implement Rapid PVST+ and test network convergence
during link failures.

### Scenario 3 - STP Security
Configure PortFast, BPDU Guard, and Root Guard
to protect the Layer 2 network.

## Verification Commands

- `show spanning-tree`
- `show spanning-tree vlan 10`
- `show spanning-tree root`
- `show spanning-tree summary`
- `show spanning-tree inconsistentports`
