# NileTech Corporate Network

A Cisco Packet Tracer enterprise network project simulating a corporate environment with two branches:

- Cairo HQ
- Alexandria Branch

## Topology

![NileTech Network Topology](images/topology.png)

## Network Architecture

Each branch consists of:

- 1 Branch Router
- 2 Multilayer Switches
- 3 Access Switches
- End Devices

The two branches are connected through a Serial WAN link.

### Main Technologies

- VLAN Segmentation
- Inter-VLAN Routing
- HSRP
- EtherChannel with LACP
- Rapid-PVST
- OSPF
- Centralized DHCP
- DHCP Relay
- DNS
- HTTP
- SSH Management

## IP Addressing

| Site | Network |
|---|---|
| Cairo | 10.10.0.0/16 |
| Alexandria | 10.20.0.0/16 |
| Cairo–Alexandria WAN | 10.255.0.0/30 |

## VLANs

| VLAN | Cairo | Alexandria |
|---:|---|---|
| 10 | HR | HR |
| 20 | IT | IT |
| 30 | Finance | Finance |
| 40 | sales | sales |
| 50 | Guest | Guest |
| 60 | servers | Design |
| 70 | Development | Development |
| 80 | Admins | Admins |
| 90 | Management | Management |

Detailed addressing and gateway information:
[`documentation/vlan-ip-addressing.md`](documentation/vlan-ip-addressing.md)

## Network Services

Server0:

- IP Address: `10.10.60.10`
- DHCP
- DNS
- HTTP

DNS:

`www.niletech.local → 10.10.60.10`

### DNS / HTTP

![DNS and HTTP](images/dns-http.png)

## Secure Management

Network devices are managed through the dedicated Management VLAN using SSH.

Example management address:

`10.10.90.2`

![SSH Management](images/ssh.png)

## Device Management

SSH is configured on all network devices.

| Credential | Value |
|---|---|
| Username | `admin` |
| Password | `cisco` |
| Enable Password | `cisco` |

These credentials are used for lab/demo purposes only.

## Security

The network implements multiple Layer 2 security mechanisms:

- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- PortFast
- BPDU Guard
- Native VLAN 999 Hardening
- DTP Hardening
- Unused Port Shutdown
- VLAN 999 for unused ports

Detailed security documentation:
[`security/README.md`](security/README.md)

## Verification

Implementation and verification outputs are organized by branch:

- HSRP
- EtherChannel
- Rapid-PVST
- OSPF
- Routing Tables

See the [`verification/`](verification/) directory.

## Project Configurations

Full device configurations are available in:

[`configs/`](configs/)

## Project File

The complete Cisco Packet Tracer project is available here:

[Download the Cisco Packet Tracer project](topology.pkt)
