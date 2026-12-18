# Network Design

SecureBank is an AI-assisted academic simulation of a fictional bank's enterprise network. Its architecture demonstrates departmental segmentation, routed branch connectivity, an ISP edge, and shared services in Cisco Packet Tracer 9.0.1. The design details below are based on the configuration review of the saved topology and device settings.

## Topology and inventory

| Site | Network devices | Endpoints and services |
| --- | --- | --- |
| Headquarters (HQ) | HQ-R1, HQ-SW1 | Management, finance, employee, and IT workstations |
| Data center (DC) | DC-SW1, connected to HQ-R1 | DNS/web, transaction, and backup servers |
| Branch 1 (BR1) | BR1-R1, BR1-SW1 | Manager, employee, and simulated ATM |
| Branch 2 (BR2) | BR2-R1, BR2-SW1 | Manager, employee, and simulated ATM |
| Simulated ISP | ISP-R1 | Public web server |

The saved lab contains four Cisco 2911 routers, four Catalyst 2960-24TT switches, ten PC-PT endpoints, four Server-PT devices, and one power distribution object. There are 22 network links. The [logical topology](images/topology.png) shows the site layout and intersite connections.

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

The branch staff VLANs contain both the manager and employee endpoints. Switch management interfaces use `.2` in VLANs 40, 50, 110, and 210 at HQ, DC, BR1, and BR2 respectively. The saved interface addressing review found no duplicate assigned IPv4 addresses.

## Routing and WAN resilience

HQ and the branch routers use IEEE 802.1Q subinterfaces over switch trunks for inter-VLAN routing. The data center connects to a dedicated routed interface on HQ-R1 through an access port in VLAN 50.

The three bank routers form a triangle of point-to-point serial links.

| WAN link | Subnet | Interface addresses |
| --- | --- | --- |
| HQ–BR1 | `10.0.0.0/30` | HQ `10.0.0.1`, BR1 `10.0.0.2` |
| HQ–BR2 | `10.0.0.4/30` | HQ `10.0.0.5`, BR2 `10.0.0.6` |
| BR1–BR2 | `10.0.0.8/30` | BR1 `10.0.0.9`, BR2 `10.0.0.10` |

RIPv2 advertises the internal networks, with automatic summarization disabled and the LAN-facing routed interfaces configured as passive. HQ-R1 originates a default route toward the branches and uses a static default route toward ISP-R1. A direct WAN link failure can leave an alternate path through the third router. Route reconvergence and service availability during a failure still need testing.

## Central services

| Server | IPv4 address | Configured or designated role |
| --- | --- | --- |
| DNS-WEB-SRV | `192.168.50.10` | DHCP, DNS, and web services |
| TRANSACTION-SRV | `192.168.50.20` | Simulated transaction service endpoint |
| BACKUP-SRV | `192.168.50.30` | Central Syslog and NTP destination |
| PUBLIC-WEB-SRV | `198.51.100.10` | Simulated external web endpoint |

The DNS server is enabled with four IPv4 address records, covering the three internal servers and the simulated public web endpoint. DHCP runs on DNS-WEB-SRV, with relay configured on the gateways for the following client VLANs.

| DHCP scope | Address range |
| --- | --- |
| HQ employees (VLAN 30) | `192.168.30.100`–`192.168.30.149` |
| BR1 staff (VLAN 110) | `192.168.110.100`–`192.168.110.149` |
| BR2 staff (VLAN 210) | `192.168.210.100`–`192.168.210.149` |

Each intended scope supplies its VLAN gateway and the central DNS server. The employee workstations are configured as DHCP clients. The remaining endpoint and server addresses are statically configured in the saved lab.

The saved DHCP service also contains a default `serverPool` entry spanning `192.168.50.0`–`192.168.51.255` with a `/24` mask and no usable default gateway. Its range extends beyond the data-center subnet and overlaps static addresses. Reviewing and correcting this scope remain open DHCP validation tasks.

## ISP edge and architectural limits

HQ-R1 uses PAT (NAT overload) for the `192.168.0.0/16` source range on its ISP-facing interface. The HQ–ISP link uses `203.0.113.0/30`, and the simulated public server is on `198.51.100.0/24`. Both external ranges fall within address blocks reserved for documentation. [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737)

- The WAN triangle provides alternate intersite routes, while HQ-R1 remains a single point of failure for data-center and ISP access.
- Each site has a single access switch. The three data-center servers share a single VLAN.
- RIPv2 is used to demonstrate dynamic routing in a small lab. Routing authentication and measured convergence remain areas for further work.
- The ATM and transaction roles represent simulated network endpoints. The lab's validation focuses on network reachability and policy behavior.

See [Security Controls](security-controls.md) for the configured policies and [Validation](validation.md) for evidence status and planned tests.
