
# Cisco Switch Configuration Lab

![Cisco](https://img.shields.io/badge/Cisco-IOS-049FD9)
![IPv4](https://img.shields.io/badge/Network-IPv4-blue)
![SSH](https://img.shields.io/badge/Security-SSH%20v2-green)
![Packet Tracer](https://img.shields.io/badge/Simulation-Packet%20Tracer-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview

This project implements and verifies a local area network
connected to a simulated external network using Cisco
Packet Tracer.

It is based on a university networking laboratory at
Hochschule Niederrhein and has been independently
recreated in a virtual environment.

The original laboratory has been extended by implementing
SSH version 2 as a secure alternative to Telnet.

## Technologies

- Cisco IOS
- Cisco Packet Tracer
- IPv4 addressing and subnetting
- Ethernet switching
- Spanning Tree Protocol (PVST)
- Switch Virtual Interface (SVI)
- ARP and ICMP
- HTTP
- Telnet and SSH

## Network Topology

![Network Topology](diagrams/topology.png)

The network consists of a workstation, two Layer 2
switches, a gateway router and an external web server.

The console connection provides local device management,
while Ethernet connections provide network communication.

### Network Equipment

| Device | Model | Function |
|---|---|---|
| My_PC | PC-PT | End device |
| My_Switch | Cisco Catalyst 2960 | Access switch |
| Central_Switch | Cisco Catalyst 2960 | Layer 2 forwarding |
| Gateway | Cisco 2911 | Inter-network routing |
| Web_Server | Server-PT | HTTP server |

## IP Addressing Table

| Device | Interface | IPv4 Address | Prefix | Default Gateway |
|---|---|---|---|---|
| My_PC | Fa0 | 192.168.1.10 | /16 | 192.168.255.254 |
| My_Switch | VLAN 1 | 192.168.1.99 | /16 | 192.168.255.254 |
| Gateway | Gi0/0 | 192.168.255.254 | /16 | N/A |
| Gateway | Gi0/1 | 209.165.200.226 | /29 | N/A |
| Web_Server | Fa0 | 209.165.200.225 | /29 | 209.165.200.226 |

### Network Segmentation

- Local network: `192.168.0.0/16`
- Simulated external network: `209.165.200.224/29`

The Central_Switch operates as a Layer 2 device without
a configured management IP address.

Both networks are directly connected to the gateway
router. Therefore, no additional static routes are required.

## Implementation

### 1. Network Setup

The physical laboratory topology was recreated using
virtual Cisco networking devices.

Ethernet and console connections were established
to enable network communication and device administration.

### 2. Switch Configuration

The following settings were implemented:

- Device hostname
- Privileged EXEC access
- Console authentication
- Disabled DNS lookup
- Management SVI using VLAN 1
- Default gateway
- MOTD security banner
- Remote management access
- Configuration persistence

[View switch configuration](configs/my-switch.txt)

### 3. Gateway Configuration

The gateway router connects the local network to the
simulated external network through two GigabitEthernet
interfaces.

[View router configuration](configs/gateway-router.txt)

### 4. Web Server

The external server was configured with a static IPv4
address, default gateway and HTTP service.

## Connectivity Testing

ICMP echo requests were used to verify communication
between the workstation and the network devices.

| Test | Destination | Result |
|---|---|---|
| Local switch connectivity | 192.168.1.99 | Passed |
| Default gateway connectivity | 192.168.255.254 | Passed |
| External server connectivity | 209.165.200.225 | Passed |
| HTTP access | Web_Server | Passed |

![Connectivity Testing](screenshots/connectivity-test.png)

## Network Protocol Analysis

Packet Tracer Simulation Mode was used to inspect
Ethernet, IPv4, ARP and ICMP protocol headers.

### ARP Address Resolution

Before communicating with a local destination, the
workstation uses ARP to resolve its MAC address.

![ARP Request](screenshots/arp-request.png)

| Field | Observed Value |
|---|---|
| Source IP | 192.168.1.10 |
| Source MAC | 0001.4343.8696 |
| Destination MAC | FFFF.FFFF.FFFF |
| Target IP | 192.168.1.99 |
| Target MAC | 0000.0000.0000 |
| ARP Opcode | 1 (Request) |

The request is transmitted as an Ethernet broadcast
because the destination MAC address is not yet known.

### Local ICMP Communication

![Local ICMP Request](screenshots/icmp-local-request.png)

| Field | Observed Value |
|---|---|
| Source IP | 192.168.1.10 |
| Destination IP | 192.168.1.99 |
| Source MAC | 0001.4343.8696 |
| Destination MAC | 00E0.8FD6.858D |
| TTL | 128 |
| ICMP Type | 8 (Echo Request) |

Since both devices belong to the same subnet,
the workstation communicates directly with the switch
without using the default gateway.

### Remote ICMP Communication

![Remote ICMP Request](screenshots/icmp-remote-request.png)

When communicating with the external web server,
the workstation sends the Ethernet frame to the
default gateway.

The destination IPv4 address identifies the final
destination, while the destination MAC address
identifies the next hop.

### Local vs. Remote Communication

| Parameter | Local Communication | Remote Communication |
|---|---|---|
| Destination IP | Switch | Web server |
| Destination MAC at source | Switch | Gateway |
| Router required | No | Yes |
| Destination subnet | Local | External |

This demonstrates the distinction between Layer 2
frame forwarding and Layer 3 packet routing.

## Security Enhancement: SSH

The original laboratory uses Telnet for remote switch
administration.

As an additional security improvement, Telnet was
replaced with SSH version 2.

The following measures were implemented:

- Local user authentication
- RSA key generation
- SSH version 2
- SSH-only VTY access
- Telnet access restriction

### SSH Verification

![SSH Access](screenshots/ssh-access.png)

Successful authentication confirms that remote
switch administration is available through SSH.

### Telnet Restriction

![Telnet Disabled](screenshots/telnet-disabled.png)

Telnet sessions are closed without granting
administrative access.

| Feature | Telnet | SSH |
|---|---|---|
| TCP Port | 23 | 22 |
| Encrypted communication | No | Yes |
| Final laboratory configuration | Disabled | Enabled |

## Troubleshooting

During implementation and verification, the following
aspects were investigated:

- Interface operational status
- IPv4 addressing and subnet masks
- Default gateway configuration
- Incorrect destination IP addresses
- Local and remote connectivity
- Remote management access

Cisco IOS diagnostic commands and ICMP testing were
used to verify the network configuration.

## Simulation File

The complete network simulation is available below:

[Download Packet Tracer Simulation](simulation/cisco-switch-configuration-lab.pkt)

Cisco Packet Tracer is required to open the project.

## Laboratory Notes

- The external network is simulated.
- Packet analysis was performed using Packet Tracer
  rather than live Wireshark captures.
- Published configuration files are sanitized extracts.
- The simulation contains laboratory-only credentials.
- VLAN 1 management is used for educational purposes.
- This configuration is not intended for production use.

## Conclusion

This project demonstrates practical knowledge of:

- Basic network infrastructure deployment
- Cisco IOS device configuration
- IPv4 addressing and subnetting
- Layer 2 switching and Layer 3 routing
- Network troubleshooting
- Ethernet, ARP and ICMP packet analysis
- Secure remote device administration

## Author

**César Romeo**

B.Sc. Computer Science Student  
Hochschule Niederrhein  
Networking & IT Infrastructure
