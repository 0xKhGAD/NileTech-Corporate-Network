# VLAN & IP Addressing

## VLAN Allocation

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

## IP Addressing

### Cairo

| VLAN | Network |
|---:|---|
| 10 | 10.10.10.0/24 |
| 20 | 10.10.20.0/24 |
| 30 | 10.10.30.0/24 |
| 40 | 10.10.40.0/24 |
| 50 | 10.10.50.0/24 |
| 60 | 10.10.60.0/24 |
| 70 | 10.10.70.0/24 |
| 80 | 10.10.80.0/24 |
| 90 | 10.10.90.0/24 |

### Alexandria

| VLAN | Network |
|---:|---|
| 10 | 10.20.10.0/24 |
| 20 | 10.20.20.0/24 |
| 30 | 10.20.30.0/24 |
| 40 | 10.20.40.0/24 |
| 50 | 10.20.50.0/24 |
| 60 | 10.20.60.0/24 |
| 70 | 10.20.70.0/24 |
| 80 | 10.20.80.0/24 |
| 90 | 10.20.90.0/24 |

## HSRP Gateway Pattern

For each VLAN:

- MLS1 = .1
- MLS2 = .2
- HSRP VIP = .3

## Routed Links

### Cairo
- Router ↔ MLS1: 10.255.1.0/30
- Router ↔ MLS2: 10.255.1.4/30

### Alexandria
- Router ↔ MLS1: 10.255.2.0/30
- Router ↔ MLS2: 10.255.2.4/30

### Cairo ↔ Alexandria WAN
- 10.255.0.0/30
