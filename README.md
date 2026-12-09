# networking-lab-01
Practical networking laboratory using Cisco IOS and Packet Tracer.


# Cisco Switch Configuration Lab

## Project Overview

This project recreates a university networking
laboratory using Cisco Packet Tracer.

The main objective is to implement, configure
and verify a basic local area network connected
to a simulated external network.

The project focuses on Cisco IOS fundamentals,
switch management, IPv4 addressing and
network protocol analysis.

**Project status:** In progress

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- IPv4
- Ethernet
- VLAN 1 (Management SVI)
- ARP
- ICMP
- Telnet
- HTTP

## Learning Objectives

- Implement a basic network topology.
- Configure static IPv4 addressing.
- Establish console access to a Cisco switch.
- Configure basic Cisco IOS settings.
- Configure a switch management interface.
- Establish remote management access.
- Verify local and remote connectivity.
- Analyze Ethernet, ARP and ICMP traffic.
- Manage and save device configurations.

## Network Topology

![Network Topology](diagrams/topology.png)

The network consists of a PC, two switches,
a gateway router and an external web server.

## IP Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| My_PC | Fa0 | 192.168.1.10 | /16 | 192.168.255.254 |
| My_Switch | VLAN 1 | 192.168.1.99 | /16 | 192.168.255.254 |
| Gateway | Gi0/0 | 192.168.255.254 | /16 | N/A |
| Gateway | Gi0/1 | 209.165.200.226 | /29 | N/A |
| Web_Server | Fa0 | 209.165.200.225 | /29 | 209.165.200.226 |

### Network Segmentation

- Local network: `192.168.0.0/16`
- Simulated external network: `209.165.200.224/29`

The Central_Switch operates as a Layer 2 device
without a configured management IP address.

## Implementation

Documentation in progress.

## Verification and Testing

Pending implementation.

## Troubleshooting

Pending implementation.

## Academic Context

Independent virtual recreation of a networking
laboratory from the Computer Science degree
at Hochschule Niederrhein.

## Author

César Romeo
Computer Science Student
Networking & IT Infrastructure
