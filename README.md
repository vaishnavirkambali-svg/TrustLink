# TrustLink: Secure Multi-Branch Banking Network

TrustLink is a Computer Networks mini project developed using Cisco Packet Tracer. It simulates a banking network connecting a Head Office and three branch offices with department-based network segmentation, static routing and access control.

## Network topology

![TrustLink network topology](screenshots/topology.png)

The Head Office connects directly to Branch A and Branch B. Branch C connects through Branch A.

## Technologies and features

- Cisco Packet Tracer
- IPv4 addressing and subnetting
- VLAN 10 (Finance), VLAN 20 (HQ Administration) and VLAN 30 (Branch Customer Service)
- 802.1Q trunking and router-on-a-stick inter-VLAN routing
- Static routing between four offices
- Extended ACLs restricting selected Customer Service-to-Finance traffic
- DHCP for both Branch C LANs
- SSH version 2 configured on HQ, Branch A and Branch B routers
- Central HTTP banking server at 192.168.10.10

## IP addressing

| Location | Finance | Other department |
|---|---|---|
| HQ | 192.168.10.0/24 | Administration: 192.168.20.0/24 |
| Branch A | 192.168.110.0/24 | Customer Service: 192.168.120.0/24 |
| Branch B | 192.168.210.0/24 | Customer Service: 192.168.220.0/24 |
| Branch C | 192.168.31.0/24 | Customer Service: 192.168.32.0/24 |

## Testing

The project report documents the following verification results:

| Test | Screenshot |
|---|---|
| Connectivity | [View](screenshots/connectivity.png) |
| Access control | [View](screenshots/access-control.png) |
| Branch C DHCP allocation | [View](screenshots/dhcp.png) |
| Banking web server | [View](screenshots/web-server.png) |
| SSH verification | [View](screenshots/ssh.png) |

Branch C clients received 192.168.31.21 and 192.168.32.21. Branch Finance connectivity to the HQ banking server was tested successfully. The server uses HTTP, not HTTPS.

## How to run

1. Install Cisco Packet Tracer.
2. Download and open `TrustLink_Banking_Network.pkt`.
3. Use device command prompts to test connectivity and access policies.
4. Open `http://192.168.10.10` from an authorized branch Finance PC.

## Scope

This is an academic simulation, not a production banking system. Future improvements include dynamic routing, centralized monitoring, stronger authentication, HTTPS and expanded security policies.

## Team project

Computer Networks (CS2403), School of Computer Science and Engineering, RV University, Bengaluru.
