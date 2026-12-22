# Network Design

## Topology

SecureBank connects HQ and two branches through a three-router serial WAN. The headquarters router also connects the data center and simulated ISP.

| Site | Network devices | Endpoints |
| --- | --- | --- |
| Headquarters (HQ) | HQ-R1, HQ-SW1 | Management, finance, employee, and IT workstations |
| Data center (DC) | DC-SW1, connected to HQ-R1 | DNS/web, transaction, and backup servers |
| Branch 1 (BR1) | BR1-R1, BR1-SW1 | Manager, employee, and simulated ATM |
| Branch 2 (BR2) | BR2-R1, BR2-SW1 | Manager, employee, and simulated ATM |
| Simulated ISP | ISP-R1 | Public web server |

The lab contains four Cisco 2911 routers, four Catalyst 2960-24TT switches, ten PC-PT endpoints, four Server-PT devices, and one power distribution object. Its [logical topology](images/topology.png) contains 22 network links.

## VLANs and IPv4 addressing

The nine bank VLANs use `/24` subnets with the router's `.1` address as the default gateway.

| Site | VLAN | Role | Subnet | Gateway |
| --- | ---: | --- | --- | --- |
| HQ | 10 | Management office | `192.168.10.0/24` | `192.168.10.1` |
| HQ | 20 | Finance | `192.168.20.0/24` | `192.168.20.1` |
| HQ | 30 | Employees | `192.168.30.0/24` | `192.168.30.1` |
| HQ | 40 | IT | `192.168.40.0/24` | `192.168.40.1` |
| DC | 50 | Bank servers | `192.168.50.0/24` | `192.168.50.1` |
| BR1 | 110 | Staff | `192.168.110.0/24` | `192.168.110.1` |
| BR1 | 120 | ATM | `192.168.120.0/24` | `192.168.120.1` |
| BR2 | 210 | Staff | `192.168.210.0/24` | `192.168.210.1` |
| BR2 | 220 | ATM | `192.168.220.0/24` | `192.168.220.1` |

Managers and employees share a staff VLAN at each branch. Switch management interfaces use `.2` in VLANs 40, 50, 110, and 210 at HQ, DC, BR1, and BR2 respectively. The configured interface and static endpoint IPv4 addresses are distinct.

## Routing and WAN resilience

HQ and both branches use router-on-a-stick inter-VLAN routing with IEEE 802.1Q subinterfaces over switch trunks. The data center connects to a dedicated routed interface on HQ-R1 through a VLAN 50 access port.

The three bank routers form a triangle of point-to-point serial links.

| WAN link | Subnet | Interface addresses |
| --- | --- | --- |
| HQ–BR1 | `10.0.0.0/30` | HQ `10.0.0.1`, BR1 `10.0.0.2` |
| HQ–BR2 | `10.0.0.4/30` | HQ `10.0.0.5`, BR2 `10.0.0.6` |
| BR1–BR2 | `10.0.0.8/30` | BR1 `10.0.0.9`, BR2 `10.0.0.10` |

RIPv2 is configured to advertise internal networks, with automatic summarization disabled and LAN-facing routed interfaces set to passive. HQ-R1 is configured to originate a default route toward the branches and has a static default route toward ISP-R1. The WAN triangle provides an alternate physical path when one intersite link is interrupted.

## Centralized services

| Server | IPv4 address | Lab role |
| --- | --- | --- |
| DNS-WEB-SRV | `192.168.50.10` | DHCP, DNS, and web services |
| TRANSACTION-SRV | `192.168.50.20` | Simulated transaction service endpoint |
| BACKUP-SRV | `192.168.50.30` | Central Syslog and NTP destination |
| PUBLIC-WEB-SRV | `198.51.100.10` | Simulated external web endpoint |

DNS is enabled on DNS-WEB-SRV with four A records for the three internal servers and the simulated public web server. The same server hosts DHCP. Relay is configured on the gateways for the employee and branch staff VLANs.

| DHCP scope | Address range |
| --- | --- |
| HQ employees (VLAN 30) | `192.168.30.100`–`192.168.30.149` |
| BR1 staff (VLAN 110) | `192.168.110.100`–`192.168.110.149` |
| BR2 staff (VLAN 210) | `192.168.210.100`–`192.168.210.149` |

Each intended DHCP pool supplies its VLAN gateway and the central DNS server. The three employee workstations use DHCP, while the remaining endpoints and servers use static addressing.

## ISP edge and PAT

HQ-R1 is configured for PAT (NAT overload) for the `192.168.0.0/16` source range on its ISP-facing interface. The HQ–ISP link uses `203.0.113.0/30` and the public server network uses `198.51.100.0/24`. Both external ranges are reserved for documentation. [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737)

## Design limitations

- HQ-R1 remains a single point of failure for data-center and ISP access. Each site's LAN also relies on a single access switch.
- RIPv2 is a legacy routing protocol used here for educational purposes. WAN interface authentication is absent.
- The default DHCP `serverPool` spans `192.168.50.0`–`192.168.51.255` with a `/24` mask and no usable default gateway. The range extends beyond its subnet and overlaps static addresses. It requires correction before relying on that scope.
- The ATM and transaction server roles model network access patterns within the simulation.

See [Security controls](security-controls.md) for traffic policies and [Validation](validation.md) for test coverage.
