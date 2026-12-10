# Static & Dynamic Routing
### Verification Screenshot
![Static and OSPF Routing](static-ospf-routing-verification.png)

## Overview

This lab focuses on IPv4 and IPv6 routing, static route
configuration, dynamic routing with OSPF, path selection,
network redundancy, and routing troubleshooting.

## Lab Objectives
 
- Configure IPv4 and IPv6 static routes
- Configure default routes
- Implement floating static routes
- Configure host and network routes
- Understand administrative distance and routing metrics
- Understand longest prefix match
- Configure single-area OSPFv2
- Configure OSPF router IDs
- Configure OSPF passive interfaces
- Configure DR and BDR elections
- Advertise a default route through OSPF
- Verify routing tables and neighbor relationships
- Troubleshoot routing and connectivity issues

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- IPv4 & IPv6 Routing
- Static Routing
- OSPFv2
- Administrative Distance
- Equal-Cost Multipath (ECMP)

## Lab Scenarios

### Scenario 1 - Static Routing
Configure network routes, host routes, and default
routes to establish connectivity between networks.

### Scenario 2 - Floating Static Routing
Configure backup routes using a higher administrative
distance and test connectivity during link failures.

### Scenario 3 - Dynamic Routing with OSPF
Configure single-area OSPF, router IDs, passive
interfaces, and neighbor relationships.

### Scenario 4 - OSPF DR/BDR Election
Configure OSPF interface priorities and verify
DR and BDR elections in a broadcast network.

### Scenario 5 - OSPF Default Route Advertisement
Configure a default route and advertise it using
default-information originate.

### Scenario 6 - IPv6 Static Routing
Configure IPv6 static and default routes and
verify end-to-end IPv6 connectivity.

## Verification Commands

- `show ip route`
- `show ipv6 route`
- `show ip protocols`
- `show ip ospf neighbor`
- `show ip ospf interface`
- `show ip ospf database`
- `show ip interface brief`
- `show ipv6 interface brief`
- `ping`
- `traceroute`
