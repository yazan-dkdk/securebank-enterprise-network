# Security Controls

## Network access policies

VLANs group users and services. Inbound ACLs on selected router subinterfaces define routed access between those groups.

| Policy | Configured traffic rules |
| --- | --- |
| HQ employees (VLAN 30) | Denies access to HQ management, finance, and the backup server. Permits DHCP and other routed traffic. |
| Branch staff (VLANs 110 and 210) | Permits DHCP and broad access from each designated manager address. Denies ordinary staff access to HQ management, finance, and the backup server, then permits other traffic. |
| Branch ATMs (VLANs 120 and 220) | Permits TCP and UDP DNS to the central DNS server and ICMP, HTTP, and HTTPS to the transaction server. Denies other routed ATM traffic. |

ACL entries are evaluated in order, giving the branch manager exceptions precedence over the staff restrictions. [Cisco IOS ACL guidance](https://www.cisco.com/c/en/us/support/docs/ip/access-lists/26448-ACLsamples.html)

## Secure administration

The three bank routers and four bank switches are configured for SSHv2 with local-user authentication. Their VTY lines accept SSH and use a standard ACL restricting the source to the HQ IT workstation (`192.168.40.10`). The switches have management addresses on their local VLAN interfaces.

## Switch security

| Control | Configured protection |
| --- | --- |
| Access ports | Explicit VLAN assignment on connected endpoint ports |
| Port security | Sticky MAC configuration on 13 endpoint-facing ports, each matching its attached endpoint |
| BPDU Guard | Enabled with PortFast on the same 13 ports |
| Unused ports | 87 unused physical switch ports configured for shutdown |

## Centralized monitoring

All seven bank network devices are configured to send Syslog messages to BACKUP-SRV (`192.168.50.30`) and use it for NTP. Logging timestamps are enabled, and the server has both services enabled. NTP authentication is disabled.

## Hardening opportunities

- Refine the broad staff and manager permissions, further isolate the shared data-center and branch staff VLANs, and consider source validation and DHCP snooping.
- Restrict trunk VLAN lists to the VLANs each link needs.
- Replace legacy IOS Type 5 secrets and reversible Type 7 console-password storage with stronger credential protection where supported. Unique administrative credentials and role-based access would further strengthen management security. [Cisco credential protection guidance](https://www.cisco.com/site/us/en/about/trust-center/protecting-secrets-on-cisco-network-devices.html)
- Review the service exposure. All four servers have FTP, TFTP, HTTP, SMTP, and POP3 enabled, and the ATM policy permits cleartext HTTP. Limit enabled services and consider authenticated NTP.

The [validation plan](validation.md) defines the proposed tests for these traffic policies and security controls.
