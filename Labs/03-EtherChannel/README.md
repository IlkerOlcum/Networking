# EtherChannel (LACP & PAgP)

## Overview

This lab focuses on link aggregation, network redundancy,
increased bandwidth, and load balancing using EtherChannel.
 ## Network Topology

![EtherChannel LACP and PAgP Topology](EtherChannel-LACP-PAgP.png)
## Lab Objectives

- Configure Layer 2 EtherChannel
- Configure Layer 3 EtherChannel
- Implement LACP and PAgP
- Configure static EtherChannel
- Configure access and trunk EtherChannels
- Understand EtherChannel negotiation modes
- Verify load balancing and link redundancy
- Troubleshoot EtherChannel configuration issues

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- EtherChannel
- LACP (IEEE 802.1AX)
- PAgP (Cisco Proprietary)
- Port-Channel Interfaces

## Lab Scenarios

### Scenario 1 - LACP
Configure Layer 2 EtherChannel using active and
passive negotiation modes.

### Scenario 2 - PAgP
Configure Layer 2 EtherChannel using desirable and
auto negotiation modes.

### Scenario 3 - Static EtherChannel
Configure EtherChannel using the on mode without
a negotiation protocol.

### Scenario 4 - Layer 3 EtherChannel
Configure routed EtherChannel interfaces using
IP addressing and Layer 3 connectivity.

## Verification Commands

- `show etherchannel summary`
- `show etherchannel port-channel`
- `show etherchannel load-balance`
- `show lacp neighbor`
- `show pagp neighbor`
- `show interfaces trunk`
- `show interfaces port-channel 1`
- `show ip interface brief`
- `ping`
