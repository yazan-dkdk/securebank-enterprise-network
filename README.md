# SecureBank Enterprise Network

SecureBank is an AI-assisted academic project in my cybersecurity portfolio, built with Cisco Packet Tracer 9.0.1. It models a fictional bank with headquarters, a data center, two branches, and a simulated ISP to explore network segmentation, multi-site routing, and centralized monitoring.

## Network topology

![SecureBank logical network topology showing headquarters, the data center, two branches, and the simulated ISP](docs/images/topology.png)

The lab includes four Cisco 2911 routers, four Catalyst 2960-24TT switches, ten PC-based endpoints (including two simulated ATMs), and four servers.

## Technical highlights

- Nine VLANs, with IEEE 802.1Q inter-VLAN routing at HQ and the branches.
- A triangular RIPv2 WAN with alternate paths between sites.
- Centralized DHCP with relay, DNS services, and PAT at the headquarters edge.
- ACL-based traffic policies and restricted SSHv2 administration.
- Sticky port security, PortFast, BPDU Guard, and shutdown of unused switch ports.
- Centralized Syslog and NTP configuration.

## Open the lab

1. Download [SecureBank.pkt](lab/SecureBank.pkt), the sanitized release.
2. Launch Cisco Packet Tracer 9.0.1 and sign in if prompted.
3. Select **File > Open** and choose the downloaded file.

The included educational credentials are intended exclusively for this simulated lab.

## Documentation

- [Network design](docs/network-design.md) covers the topology, addressing plan, routing, and network services.
- [Security controls](docs/security-controls.md) describes access policies, device hardening, and monitoring.
- [Validation](docs/validation.md) records historical tests, release checks, and proposed operational tests.
