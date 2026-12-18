# SecureBank Enterprise Network

SecureBank is an AI-assisted academic enterprise network security simulation built with Cisco Packet Tracer 9.0.1. It models a fictional bank with a headquarters, a data center, two branches, and a simulated ISP connection.

## Open the lab

1. Download the sanitized release, [SecureBank.pkt](lab/SecureBank.pkt).
2. Launch Cisco Packet Tracer 9.0.1 and sign in if prompted.
3. Select **File > Open** and choose the downloaded file.

The release removes saved command history and personal file metadata while preserving the network configuration. The included educational credentials are intended exclusively for this simulated lab. The project owner confirmed that the manually configured credentials have never been reused elsewhere.

## Network topology

![SecureBank logical network topology showing headquarters, the data center, two branches, and the simulated ISP](docs/images/topology.png)

The design uses four Cisco 2911 routers, four Catalyst 2960 switches, ten PC-based endpoints (including two simulated ATMs), and four servers.

## Technical highlights

- Nine VLANs for departmental, server, branch staff, and ATM network segmentation.
- IEEE 802.1Q inter-VLAN routing and a triangular RIPv2 WAN with alternate intersite paths.
- Centralized DHCP with relay, DNS services, and PAT at the headquarters edge.
- Network access control through ACLs and restricted SSHv2 administration.
- Sticky port security, PortFast, BPDU Guard, and shutdown of unused switch ports.
- Centralized Syslog and NTP configuration for the bank's network devices.

## Validation and scope

A configuration review verified the saved topology and device settings. The sanitized release passed binary integrity, configuration preservation, and native Packet Tracer opening checks.

The project owner confirmed successful historical testing of DHCP and gateway connectivity. Supporting test outputs are unavailable. Operational testing on the release, including WAN failover and security control enforcement, remains pending.

The lab demonstrates enterprise networking and security concepts. The headquarters router remains a single point of failure for data-center and ISP access, and further hardening and operational validation are needed.

## Documentation

- [Network design](docs/network-design.md) — topology, VLANs, addressing, routing, and services.
- [Security controls](docs/security-controls.md) — access policies, device hardening, monitoring, and limitations.
- [Validation](docs/validation.md) — release verification, historical test results, and planned operational tests.

## Lab file availability

The sanitized release is included in this repository. The original Packet Tracer backup remains local and is excluded from Git.
