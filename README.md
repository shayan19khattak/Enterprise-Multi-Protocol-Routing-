
# Enterprise Multi-Protocol Routing 

## Overview

This project demonstrates the implementation of an enterprise network using multiple routing protocols in **GNS3**. The objective was to configure, test, and troubleshoot OSPF Multi-Area, RIP, Static Routing, Floating Static Routes, and Route Redistribution.

## Tools and Technologies

- GNS3
- Cisco 7200 Routers
- Cisco IOS
- VPCS (Virtual PCs)

## Network Topology

The network consists of:
- 5 Cisco 7200 routers (R1–R5)
- 2 Virtual PCs (PC1 and PC2)
- Point-to-point router connections
- A redundant link between R4 and R5

### Topology Screenshot

Add your complete GNS3 topology screenshot below:

![Network Topology](screenshots/topology.png)

## IP Addressing Scheme

| Connection | Network | IP Addresses |
|---|---|---|
| R1 – R2 | 10.0.12.0/30 | 10.0.12.1, 10.0.12.2 |
| R2 – R3 | 10.0.23.0/30 | 10.0.23.1, 10.0.23.2 |
| R3 – R4 | 10.0.34.0/30 | 10.0.34.1, 10.0.34.2 |
| R1 – R5 | 10.0.15.0/30 | 10.0.15.1, 10.0.15.2 |
| R4 – R5 | 10.0.45.0/30 | 10.0.45.1, 10.0.45.2 |
| PC1 LAN | 192.168.40.0/24 | Gateway: 192.168.40.1 |
| PC2 LAN | 192.168.50.0/24 | Gateway: 192.168.50.1 |

## Configurations Implemented

### 1. OSPF Multi-Area Routing
- Configured OSPF process 1.
- Implemented Area 0 and Area 10.
- Configured R2 as the Area Border Router (ABR).
- Verified OSPF neighbor adjacencies and routing tables.

### 2. RIP Version 1 and Version 2
- Configured RIP on R1 and R5.
- Tested RIPv1 and RIPv2.
- Verified routing protocol settings using `show ip protocols`.

### 3. Route Redistribution
- Redistributed RIP routes into OSPF.
- Redistributed OSPF routes into RIP.
- Verified route learning between the routing domains.

### 4. Static Routing
- Configured static routes to provide manually defined paths between networks.
- Verified static route entries using routing table commands.

### 5. Floating Static Routing
- Configured a primary static route through the direct R4–R5 link.
- Configured a backup route through R1 with a higher administrative distance.
- Tested automatic failover by disabling the primary link.
- Verified restoration of the primary route.

## Connectivity and Verification

The following tests were performed:

- OSPF neighbor verification.
- Routing table inspection.
- RIP protocol verification.
- Static and floating static route verification.
- PC1-to-PC2 connectivity testing.
- PC2-to-PC1 connectivity testing.
- Traceroute testing between end devices.



## Key Learning Outcomes

- Understanding OSPF multi-area architecture.
- Working with RIPv1 and RIPv2.
- Understanding route redistribution between routing protocols.
- Implementing static and floating static routes.
- Testing network redundancy and failover.
- Troubleshooting routing and connectivity issues using Cisco IOS commands.

## Conclusion

This assignment provided practical experience in designing and configuring an enterprise multi-protocol network using GNS3. It strengthened my understanding of dynamic routing, route redistribution, network redundancy, and troubleshooting.

---


